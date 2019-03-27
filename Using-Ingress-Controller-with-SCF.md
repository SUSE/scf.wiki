# Ingress Controller on SCF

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

   



  

