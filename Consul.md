## 部署参考文章

### Secure Service Mesh Communication Across Kubernetes Clusters
https://learn.hashicorp.com/tutorials/consul/kubernetes-mesh-gateways

### Service Mesh Communication Across Kubernetes Clusters
https://medium.com/avmconsulting-blog/service-mesh-communication-across-kubernetes-clusters-cc2a23537a77

First, you will need to add the HashiCorp Helm chart.

    helm repo add hashicorp https://helm.releases.hashicorp.com

Verify that you have access to the Consul Helm chart.

    helm search repo hashicorp/consul

Finish configuring dc1 and the Consul agents. Below is a complete Consul datacenter configuration file, dc1-values.yaml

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
connectInject:
  enabled: true
controller:
  enabled: true

```