# Practical viva

| Question | Short answer |
|---|---|
| What does Docker package? | An image contains the application and runtime dependencies. A container runs that image. |
| Why multi-stage builds? | Only the compiled Angular files or JAR enter the final Nginx or JRE image. |
| What does GitHub Actions verify? | The CI job builds both images and exercises HTTP endpoints with MySQL before publishing. |
| Why Docker Hub and SHA tags? | The registry distributes images and the tag identifies the source revision. Digests identify exact content. |
| What does Kubernetes manage? | Controllers reconcile workloads with their declared state. |
| Why Minikube? | It runs a local cluster inside Docker for this exercise. |
| What is a namespace? | A scope for names and access rules, here food-ordering. |
| What is a Pod? | The scheduling unit for containers sharing networking and mounted volumes. |
| What does a Deployment manage? | Rollouts and desired replica counts through ReplicaSets. |
| What does a ReplicaSet do? | It maintains the requested number of matching Pods. |
| How does a Service work? | A stable DNS name and virtual endpoint route traffic to selected ready Pods. |
| What is ClusterIP? | A cluster-internal virtual service address. |
| What is NodePort? | A port on each node forwarding to a Service. |
| When use Ingress? | An Ingress controller routes external HTTP requests by host and path. |
| ConfigMap or Secret? | Use ConfigMaps for settings and Secrets for credentials. Base64 provides no encryption. Restrict access. |
| What is a PersistentVolume? | Storage with a lifecycle independent of a Pod. |
| What is a PVC? | A namespaced request for volume capacity and access modes. |
| What is a StorageClass? | A policy selecting a provisioner and storage parameters. |
| Requests versus limits? | Requests guide scheduling. CPU limits throttle and exceeding memory limits can cause termination. |
| Why liveness? | Repeated failure causes a container restart. |
| Why readiness? | Failure removes the Pod from normal Service traffic. |
| Why startup? | It delays other probes until initialization succeeds. |
| What does Prometheus do? | Scrapes and stores timestamped metric series. |
| What does Grafana do? | Queries data sources, displays panels and evaluates alerts. |
| What is Actuator? | Spring Boot operational endpoints for health and metrics. |
| What is Micrometer? | A metrics API with a Prometheus registry for exporting measurements. |
| What is PromQL? | Prometheus query language. rate estimates average per-second counter increase over a window. |
| How does a histogram work? | Cumulative buckets count observations below each upper bound. |
| What is P95 latency? | The response time at or below which approximately 95 percent of requests finish. |
| Why require two minutes for alerting? | A short breach can recover during Pending before the alert fires. |
