# Request and monitoring paths

```text
Windows browser -> localhost:8088 -> frontend NodePort service:80 -> Nginx
                                      /api/ -> backend ClusterIP:8080 -> Spring
                                               JDBC -> mysql ClusterIP:3306 -> /var/lib/mysql
                                                                                |
                                                                           2Gi RWO PVC
Grafana -> http://prometheus:9090 -> backend.food-ordering.svc.cluster.local:8080/actuator/prometheus
```

The browser uses same-origin paths. Cluster DNS resolves the service names in food-ordering. kubectl forwards to the selected service Pod on loopback because the Docker driver node network may be unreachable from Windows. No Ingress controller is required. Grafana listens on 3000 inside its Pod only.

The food ConfigMap supplies the database host, schema, port and Micrometer histogram setting. food-auth supplies separate application, root and Grafana credentials. Spring receives only the application pair. JDBC allows public key retrieval without TLS for this isolated exercise. Use authenticated TLS outside the lab.

The default standard provisioner binds MySQL data to a node-local volume. Recreate avoids two writers. The probe authenticates over TCP and runs SELECT 1. The menu is hardcoded and the order handler echoes the items with a timestamp ID. Neither uses SQL. Actuator health and the SQL probe test the database separately. Monitoring history and Grafana runtime changes are ephemeral. Files reprovision the dashboard and rule.

The backend uses /health for startup, readiness and liveness. This tests HTTP availability independently of JDBC. The frontend checks /. CPU and memory settings in k8s are also captured in reports/limits.json.
