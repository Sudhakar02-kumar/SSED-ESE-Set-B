# SSED ESE Set B - Food Ordering Application

## Student Details
- Name: Sudhakar Kumar
- Section: AIML-C
- University Roll Number: 2400291530190

## Technology Stack
- Frontend: Angular and Nginx
- Backend: Spring Boot and Java 17
- Database: MySQL 8.0
- Containerization: Docker
- Orchestration: Kubernetes
- Monitoring: Prometheus and Grafana

## Docker Hub Images
- https://hub.docker.com/r/sudhakarkumar178/food-frontend
- https://hub.docker.com/r/sudhakarkumar178/food-backend

## Build and Push

    docker build -t sudhakarkumar178/food-backend:v1 ./backend
    docker build -t sudhakarkumar178/food-frontend:v1 ./frontend
    docker push sudhakarkumar178/food-backend:v1
    docker push sudhakarkumar178/food-frontend:v1

## Kubernetes Deployment

    kubectl apply -f k8s/00-namespace.yaml
    kubectl apply -f k8s/01-configmap.yaml
    kubectl apply -f k8s/02-secret.yaml
    kubectl apply -f k8s/03-database-pvc.yaml
    kubectl apply -f k8s/04-database.yaml
    kubectl apply -f k8s/05-backend.yaml
    kubectl apply -f k8s/06-frontend.yaml
    kubectl apply -f k8s/08-prometheus-config.yaml
    kubectl apply -f k8s/08-prometheus.yaml
    kubectl apply -f k8s/09-grafana.yaml

## Verification Commands

    kubectl get pods,svc,pvc -n food-ordering
    kubectl get deployments -n food-ordering
    curl http://localhost:30080/api/menu
    curl http://localhost:30080/actuator/health
    curl http://localhost:30080/actuator/prometheus

## Application URLs
- Application: http://localhost:30080
- Menu API: http://localhost:30080/api/menu
- Health: http://localhost:30080/actuator/health
- Metrics: http://localhost:30080/actuator/prometheus
- Prometheus: http://localhost:30090
- Prometheus Targets: http://localhost:30090/targets
- Prometheus Alerts: http://localhost:30090/alerts
- Grafana: http://localhost:30300

## Q1 - Docker and Kubernetes Implementation
- Multi-stage Docker builds
- Docker Hub image publishing
- Dedicated food-ordering namespace
- Frontend, backend and MySQL deployments
- ClusterIP and NodePort services
- ConfigMap and Secret
- MySQL persistent volume claim
- CPU and memory requests and limits
- Backend liveness and readiness probes
- Kubernetes service DNS
- Successful menu and demo order testing

## Q2 - Prometheus and Grafana Monitoring

Prometheus scrapes the Spring Boot backend every 15 seconds.

### Grafana Dashboard

Dashboard Name: Food Ordering Application Performance

Import grafana/dashboard.json into Grafana using the
Prometheus data source.

Dashboard Panels:
- HTTP Request Rate
- P95 Response Latency
- HTTP 5xx Error Rate
- Backend Scrape Availability

### PromQL Queries

Request Rate:

    sum(rate(http_server_requests_seconds_count[5m]))

P95 Latency:

    histogram_quantile(0.95,sum by (le) (rate(http_server_requests_seconds_bucket[5m])))

5xx Error Rate:

    sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))

### Alert Configuration
- Alert Name: FoodOrderingHighP95Latency
- Threshold: P95 latency greater than 1 second
- Duration: 2 minutes
- Evaluation Interval: 15 seconds
- Minimum Traffic: greater than 0.1 requests/sec

### Alert Testing

A separate simulated latency of 1.5 seconds was used.
Both Pending and Firing states were verified.
The temporary simulation rule was removed after testing.

## Final Verification Results
- Backend image successfully built and pushed.
- Frontend image successfully built and pushed.
- All five Kubernetes pods running with zero restarts.
- MySQL and Grafana PVCs successfully bound.
- Application menu loaded successfully.
- Demo order placed successfully.
- Backend health endpoint returned UP.
- MySQL service connectivity verified.
- Prometheus backend target UP.
- Grafana dashboard displaying application metrics.
- Alert simulation successfully tested.

## Limitations
- Demo orders are not persisted by the starter application.
- Backend scrape availability is displayed instead of
  Kubernetes readiness because kube-state-metrics is not installed.
- Secret credentials are demonstration values only.
- Application URLs are local to the Kubernetes host.
- Simulated alert testing does not represent actual high latency.
- Prometheus metric history is not persisted across pod replacement.

## Conclusion

The food ordering application was successfully containerized,
deployed on Kubernetes, and monitored using Prometheus and Grafana.
Docker images were published to Docker Hub and alert functionality
was verified through controlled simulation.

