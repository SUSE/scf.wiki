## Experimental SCF Installation With Eirini Enabled

---
**IMPORTANT:** There are some cloud specific settings for [Azure Kubernetes Cluster](https://www.suse.com/documentation/cloud-application-platform-1/book_cap_guides/data/cha_cap_depl-azure.html) and [Amazon Kubernetes Cluster](https://www.suse.com/documentation/cloud-application-platform-1/book_cap_guides/data/cha_cap_eks.html), we strongly recommend to read them first.
---

## General Considerations

* ``eirini`` namespace should be available in kubernetes before deploying scf
* ``cf ssh`` to apps doesn't work (yet, but it's possible to ssh via kubectl into the apps pods)
* Restarting a cluster might cause losing of your apps logs
* Heapster needs to be installed (in some cases manually, e.g. AWS): is required to display apps metrics (CPU/RAM/DISK usage)
* Air gapped environments or usage of manual certificates are not supported with Eirini

### scf-config-values

To enable Eirini, we need to disable Diego, and enable Eirini explictly in the `scf-config-values.yaml` file:

```yaml
enable:
  eirini: true
[...]
sizing:
  diego_api:
    count: 0
  diego_brain:
    count: 0
  diego_cell:
    count: 0
  diego_ssh:
    count: 0
  eirini:
    count: 1
kube:
  auth: rbac
```

(You need `kube.auth: rbac` otherwise some components needed for Eirini will not be deployed correctly)

**Note** The relevant parts that are enabling Eirini are the sizing, and the ```env.ENABLE_EIRINI=true```. We need to set the sizing of Diego to 0 to disable it completely.

### Deploying SCF

```bash
$> kubectl create -f - <<< '{"kind": "Namespace","apiVersion": "v1","metadata": {"name": "eirini","labels": {"name": "eirini"}}}' # create eirini namespace

$> helm repo add suse https://kubernetes-charts.suse.com/

$> helm repo update

$> helm install suse/uaa --name susecf-uaa --namespace uaa --values scf-config-values.yaml

$> watch -c "kubectl get pods --namespace uaa" # wait for uaa to come up

$> SECRET=$(kubectl get pods --namespace uaa \
-o jsonpath='{.items[?(.metadata.name=="uaa-0")].spec.containers[?(.name=="uaa")].env[?(.name=="INTERNAL_CA_CERT")].valueFrom.secretKeyRef.name}')

$> CA_CERT="$(kubectl get secret $SECRET --namespace uaa \
-o jsonpath="{.data['internal-ca-cert']}" | base64 --decode -)" && echo $CA_CERT

$> helm install suse/cf --name susecf-scf --namespace scf --values scf-config-values.yaml --set "secrets.UAA_CA_CERT=${CA_CERT}"

$> watch -c "kubectl get pods --namespace scf" # wait for scf to come up

```

**Note:** Some pods will go not go into ready state when DNS has not been set up. DNS setup can be done in paralell.

### DNS Setup

To setup the dns you need to get all active loadbalancers using `kubectl get services --all-namespaces|grep public`
Set the DNS according to the following table:

Entry                         | Service                 | Type  | Comment
------------------------------|-------------------------|-------|------------------
example.domain.tld            | router-gorouter-public  | A     | Use IP of LB
*.example.domain.tld          | router-gorouter-public  | A     | Use IP of LB
tcp.example.domain.tld        | tcp-router-public       | CNAME |
uaa.example.domain.tld        | uaa-public              | CNAME |
*.uaa.example.domain.tld      | uaa-public              | CNAME |


### Installing Heapster

---
**Important:** Heapster is deprecated and has been archived/retired upstream (see https://github.com/kubernetes-retired/heapster for details). It is going to be replaced by metrics server (https://github.com/kubernetes-incubator/metrics-server) which is not working with eirini (yet).

---
Depending on your cluster configuration, you might need to deploy Heapster if not already present.
You can install the latest stable Heapster via helm:

```bash
$> helm install --name heapster --namespace kube-system stable/heapster
```
(in which case you will probably need to change `env.EIRINI_KUBE_HEAPSTER_ADDRESS` in your `scf-config-values.yaml` file to match the default port of heapster [which is 8082](https://github.com/helm/charts/tree/master/stable/heapster#configuration))

or you can deploy using the following 2 commands that take care of rbac as well (no additional configuration needed in the `scf-config-values.yaml` this way):

```bash
$> kubectl apply --filename https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/rbac/heapster-rbac.yaml
```

```bash
$> kubectl apply --filename https://raw.githubusercontent.com/kubernetes/heapster/master/deploy/kube-config/standalone/heapster-controller.yaml
```

See also the [official heapster docs](https://github.com/helm/charts/tree/master/stable/heapster#quickstart) for reference

**Note:** It will take a couple of minutes for the heapster metrics to be visible in the console or in `cf app <someapp>`.