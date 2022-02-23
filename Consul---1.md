## Deploy microservices

Change contexts to communicate with Consul datacenter dc1

    kubecm switch

The service definition includes one Consul specific annotations:

* **"consul.hashicorp.com/connect-inject": "true"** - ensures that the service is deployed into the Consul service mesh with a sidecar proxy and automatically registered in the Consul catalog.
* **"consul.hashicorp.com/transparent-proxy": "false"** - use explicit upstreams instead of transparent proxy to connect to dc2. Use a ServiceResolver if you want to use transparent proxy. Note that this example disables transparent proxy for all upstream connections. You can omit this annotation to mix and match upstream connections with both transparent proxy and explicit upstreams.
* **"consul.hashicorp.com/connect-service-upstreams"**: "static-server:8080:dc2" - directs requests to the static-server service in dc2 using an explicit upstream. You can access static-server on port 8080.