https://cloud.tencent.com/developer/article/1651030

    curl -k https://localhost:8501/v1/catalog/nodes

    curl -k https://localhost:8501/v1/catalog/nodes -datacenter=dc1


    pip install python-consul

https://www.consul.io/docs/k8s/dns

通过coredns跨k8s集群解析DNS
http://www.huilog.com/?p=1420

修改coredns配置文件

    kubectl edit configmap coredns --namespace kube-system
    kubectl edit deployment coredns --namespace kube-system

dns解析
https://toutiao.io/posts/1mtngi/preview
基于External-DNS的多集群Ingress DNS实践
https://segmentfault.com/a/1190000019406545


