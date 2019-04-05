This is a guide on how to run scf on [`microk8s`](https://microk8s.io/)

microk8s run a kubernetes cluster as a snap (https://snapcraft.io/).All processes are local to your host machine.

## Enable swap accounting (only for diego)

**If you are using Eirini you shouldn't need to do this.**
(we will use diego in this example so you need it)

If you are using `diego` you need to ensure is that you have swapaccount enabled on your host system
(since this is the kernel that is being used by all the containers).
All you need to do is to add swapaccount=1 in your kernel options.
Here is how I did that but you should use whatever works for your system:

- Edit `/etc/default/grub` and add `swapaccount=1` in the `GRUB_CMDLINE_LINUX_DEFAULT` (or `GRUB_CMDLINE_LINUX`)
- Update grub: `sudo grub2-mkconfig -o /boot/grub2/grub.cfg`
- Reboot your system to apply the change

## Install microk8s

For opensuse: https://forum.snapcraft.io/t/installing-snap-on-opensuse/8375
Other: https://docs.snapcraft.io/installing-snapd/6735

## Start snap

```
sudo systemctl start snapd
export PATH=$PATH:/snap/bin # maybe make this permanent in your .bashrc
```

## Start microk8s

```
# Install MicroK8s:
snap install microk8s --classic
# Start MicroK8s:
microk8s.start
# Enable kube dns and the default storage class:
microk8s.enable dns storage
# Point kubectl to your cluster:
microk8s.config > microk8s_kubeconfig
export KUBECONFIG=$PWD/microk8s_kubeconfig
watch kubectl get pods -n kube-system
```
Wait until both pods become ready (hostpath-provisioner-* and kube-dns-*).
You might have to open the firewall and also permit the communication between the pods using this fix:
https://microk8s.io/docs/#my-pods-cant-reach-the-internet-but-my-microk8s-host-machine-can

```
sudo iptables -P FORWARD ACCEPT
```

## Allow privileged containers

Some of the pods will try to run containers in privileged mode and you need to allow this on your cluster.

```
echo "--allow-privileged=true" | sudo tee -a /var/snap/microk8s/current/args/kubelet
echo "--allow-privileged=true" | sudo tee -a /var/snap/microk8s/current/args/kube-apiserver
```

## Don't inherit DNS

In some cases the values you have in your `/etc/resolv.conf` on your host system
can affect the DNS inside the pods. To be on the safe side, don't let your local
resolv.conf file be inherited in side the pods:

```
echo '--resolv-conf=""' | sudo tee -a /var/snap/microk8s/current/args/kubelet
```

## Fix helm install

Install helm (later step) won't work because of this: https://github.com/helm/helm/issues/1455#issuecomment-257352027
To fix it you need this: https://github.com/kubernetes/kubernetes/issues/22770#issuecomment-266215007
Apply the fix:

```
echo '--kubelet-preferred-address-types=InternalIP,Hostname,ExternalIP' | sudo tee -a /var/snap/microk8s/current/args/kube-apiserver
```

## Restart microk8s

To apply the previous changes you need to restart microk8s:

```
microk8s.stop
microk8s.start
```

## Create and scf-config-values.yaml file

```
microk8s_ip=$(kubectl get nodes -o json | jq -r -c '.items[0].status.addresses[] | select(.type | contains("InternalIP"))'.address)

cat > scf-config-values.yaml <<EOF
env:
  # Enter the domain you created for your CAP cluster
  DOMAIN: ${microk8s_ip}.nip.io

  # UAA host and port
  UAA_HOST: uaa.${microk8s_ip}.nip.io
  UAA_PORT: 2793

kube:
  # The IP address assigned to the kube node pointed to by the domain.
  external_ips: ["${microk8s_ip}"]

  # Run kubectl get storageclasses
  # to view your available storage classes
  storage_class:
    persistent: "microk8s-hostpath"
    shared: "shared"

  # The registry the images will be fetched from.
  # The values below should work for
  # a default installation from the SUSE registry.
  registry:
    hostname: "registry.suse.com"
    username: ""
    password: ""
  organization: "cap"
  auth: none

secrets:
  # Create a password for your CAP cluster
  CLUSTER_ADMIN_PASSWORD: password

  # Create a password for your UAA client secret
  UAA_ADMIN_CLIENT_SECRET: password
EOF
```

## Install helm and deploy tiller

Follow the instructions here to install helm:

https://helm.sh/docs/using_helm/#initialize-helm-and-install-tiller

Deploy tiller:

```
helm init --upgrade
watch helm version
# Wait until the "Server" part appears
```

## Deploy UAA

```
helm repo add suse https://kubernetes-charts.suse.com/
helm install suse/uaa --name susecf-uaa --namespace uaa --values scf-config-values.yaml
watch -c 'kubectl get pods --namespace uaa'
```

## Deploy SCF

If the UAA pods are up and ready you can continue deploying scf:

```
SECRET=$(kubectl get pods --namespace uaa \
-o jsonpath='{.items[?(.metadata.name=="uaa-0")].spec.containers[?(.name=="uaa")].env[?(.name=="INTERNAL_CA_CERT")].valueFrom.secretKeyRef.name}')

CA_CERT="$(kubectl get secret $SECRET --namespace uaa \
-o jsonpath="{.data['internal-ca-cert']}" | base64 --decode -)"

helm install suse/cf --name susecf-scf --namespace scf \
--values scf-config-values.yaml \
--set "secrets.UAA_CA_CERT=${CA_CERT}"
watch kubectl get pods -n scf
```

## Login to scf

If all pods in the scf namespace are up and ready you can login to scf:

```
cf api --skip-ssl-validation https://api.${container_ip}.nip.io
cf login -u admin -p password -o system
cf create-space default
cf target -s default
```

## Deploy 12factor app

```
git clone https://github.com/scf-samples/12factor.git
cd 12factor
cf push
```

Your app should be reachable on your browser:

```
xdg-open https://12factor.${container_ip}.nip.io
```

## Delete the cluster

```
./kind delete cluster --name=${cluster_name}
```
