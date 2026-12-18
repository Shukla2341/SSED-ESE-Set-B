# Pull request draft

**Ashutosh Shukla**
University roll number pending

## Set B — Campus Eats deployment and monitoring

I deployed Angular and Nginx, Spring Boot and MySQL in the food-ordering namespace on a local Docker-backed Minikube cluster. The frontend uses a NodePort and a Windows loopback forward at http://127.0.0.1:8088. This address is local to the laptop. MySQL uses a 2 GiB persistent claim. Demo orders return an ID without writing to the database.

The [frontend](https://hub.docker.com/r/ashutoshshukla9335/food-frontend/tags) and [backend](https://hub.docker.com/r/ashutoshshukla9335/food-backend/tags) use the published CI revision eb72645670fba23ab23b7db3c2bb92465bcde1cf.

Prometheus scrapes Actuator every 15 seconds. Grafana shows throughput, P95, 5xx rate and target availability. A traffic-gated alert evaluates every 30 seconds and fires after two minutes above one second. A separate synthetic series demonstrates evaluation without introducing production latency. See screenshots and evidence for results and README for reproduction.

## Submission checklist

- [ ] Fill in university roll number.
- [ ] Approve push to [the verified fork](https://github.com/Shukla2341/SSED-ESE-Set-B) on master.
- [ ] Approve and open the mandatory PR to [the Set B parent](https://github.com/atindeRR/SSED-ESE-Set-B). Copy the PR URL.
- [ ] Submit repository and PR links, source archive including README, configuration, screenshots and evidence to Moodle. Exclude local reports and credentials.
