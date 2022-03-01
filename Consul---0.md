## 部署参考文献

### Secure Service Mesh Communication Across Kubernetes Clusters
https://learn.hashicorp.com/tutorials/consul/kubernetes-mesh-gateways

### Service Mesh Communication Across Kubernetes Clusters
https://medium.com/avmconsulting-blog/service-mesh-communication-across-kubernetes-clusters-cc2a23537a77

## Use Helm to install Consul on your existing Kubernetes clusters

First, you will need to add the HashiCorp Helm chart.

    helm repo add hashicorp https://helm.releases.hashicorp.com

Verify that you have access to the Consul Helm chart.

    helm search repo hashicorp/consul

Finish configuring dc1 and the Consul agents. Below is a complete Consul datacenter configuration file, helm-consul-dc1-values.yaml

```
global:
  name: consul
  datacenter: dc1
  federation:
    enabled: true
    createFederationSecret: true
  tls:
    enabled: true
server:
  replicas: 1
ui:
  enabled: true
meshGateway:
  enabled: true
  replicas: 1
  service:
    annotations: |
      service.kubernetes.io/qcloud-loadbalancer-internal-subnetid: subnet-83cxh7ds
connectInject:
  enabled: true
controller:
  enabled: true

```

Your kubectl context should be connected to the Kubernetes cluster where you are deploying Consul datacenter dc1

    kubecm switch

Use helm to install Consul with the hashicorp/consul chart.

    helm install -f helm-consul-dc1-values.yaml consul hashicorp/consul --wait

Set mesh gateway mode

```
apiVersion: consul.hashicorp.com/v1alpha1
kind: ProxyDefaults
metadata:
  name: global
spec:
  meshGateway:
    mode: local
```

Use kubectl to apply the CRD.

    kubectl apply -f proxy-defaults.yaml

Export secrets

    kubectl get secret consul-federation -o yaml > consul-federation-secret.yaml

Deploy Consul datacenter dc2

    kubecm switch

Create the federation secret in dc2.

    
    kubectl apply -f consul-federation-secret.yaml

Create the customized chart dc2-values.yaml

```
global:
  name: consul
  datacenter: dc2
  tls:
    enabled: true
    caCert:
      secretName: consul-federation
      secretKey: caCert
    caKey:
      secretName: consul-federation
      secretKey: caKey
  federation:
    enabled: true
server:
  replicas: 1
  extraVolumes:
    - type: secret
      name: consul-federation
      items:
        - key: serverConfigJSON
          path: config.json
      load: true
connectInject:
  enabled: true
controller:
  enabled: true
meshGateway:
  enabled: true
  replicas: 1
  service:
    annotations: |
      service.kubernetes.io/qcloud-loadbalancer-internal-subnetid: subnet-83cxh7ds
```

Finally, use helm to install Consul.

    helm install -f helm-consul-dc2-values.yaml hashicorp hashicorp/consul --wait

Set mesh gateway mode

    kubectl apply -f proxy-defaults.yaml

Verify the datacenters are connected

    kubectl exec statefulset/consul-server -- consul members -wan