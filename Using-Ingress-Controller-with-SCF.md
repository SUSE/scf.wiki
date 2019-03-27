

This page summarizes the steps for deploying SCF with an Ingress Controller (note that only nginx Ingress Controller has been tested). Deployment on public cloud platforms will be similar where the Ingress Controller is set up as a Kube service of type LoadBalancer whereas on Vagrant and CaaSP we'll need to make use of the `controller.service.externalIPs` values parameter to point to the master node.

## Background

On a public cloud platform SCF services can be deployed as load balanced services (`services.loadbalanced` is true) which sets up one or more (usually L4) cloud provider load balancers for each public service (1 in UAA, 3 in SCF nampspace). We also need to keep track of different ports the services are exposed on (2793 for UAA, (4)443 for GoRouter etc.). With an Ingress Controller there is only one load balancer and all traffic can flow through the 80/443 ports on the controller.

## Steps

* Set up your k8s cluster in preparation for deploying SCF. This includes installing Helm/Tiller and the other pre-requisites around storage classes etc. - follow the instructions from the documentation.

* Install the nginx Ingress Controller
  
  `helm install --name nginx-ingress stable/nginx-ingress --set rbac.create=true`

  This will setup the controller in the `default` namespace - you can pick a different namespace. After a while an Ingress Controller service will be deployed with an external IP/hostname (IP on AKS/GKE, hostname on EKS)

  `kubectl get svc nginx-ingress-controller`


```
NAME                       TYPE           CLUSTER-IP     EXTERNAL-IP      PORT(S)                      
nginx-ingress-controller   LoadBalancer   10.63.248.70   35.233.191.177   80:30344/TCP,443:31386/TCP
```

* Set up appropriate DNS records (CNAME for EKS, A records for AKS and GKE) corresponding to the controller service hostname/IP with the following entries (replace `yourdomain.com` with the value of the actual domain):

`yourdomain.com`
`*.yourdomain.com`
`uaa.yourdomain.com`
`*.uaa.yourdomain.com`

* Now we can deploy UAA with its own set of Ingress rules. The routing rules are pre-defined in a separate `Ingress.template` definition in the chart's UAA templates directory but you'll need to specify certificate and key values for TLS connections to the Ingress controller - update the `tls.crt` and `tls.key` with the appropriate b64-encoded values of the server cert and the private key you'd like to use with the Ingress Controller. Note that the certificate you use must have the UAA-based Subject Alternative Names (SAN) mentioned above (if OTOH you choose to use one cert for both UAA and SCF then it must have all of the SANs listed above). 

* Make the following changes in the helm chart values yaml to trigger the creation of the Ingress objects

```
UAA_PORT: 443
...
services:
  ingress:
    class: "nginx"
    backends:
      uaa:
        port: 2793
```
Note the port changes to make sure all communications to UAA are routed through the Ingress Controller and on to the appropriate UAA backend. 

* Deploy UAA through helm as usual. It's useful to follow the Ingress Controller logs (`kubectl logs <IC-pod> -f`) as you deploy as you'll be able to spot any certificate related errors right away, e.g., if the certificate and/or key specified in the Ingress definition is invalid the Ingress Controller will fall back on using its own 'fake certificate' - if that happens, go back and fix the errors and redeploy UAA. 

* Once all UAA pods are up and ready check UAA is working. 

`curl --cacert <CA cert used to sign the Ingress Controller cert> https://uaa.yourodomain.com/well-known/openid-configuration` should return the expected token data without any certificate validation errors.

 





   



  

