# End-to-End Kubernetes Monitoring and Alerting System

Implémentation complète du monitoring et de l'alerting Kubernetes avec **Prometheus**, **Node Exporter**, **Kube-State-Metrics**, **Grafana** et **Alertmanager**.

## Structure
- `helm/kube-prometheus-stack-values.yaml` : Configuration Helm (`kube-prometheus-stack`)
- `grafana/cluster-health-dashboard.json` : Dashboard Grafana (CPU, RAM, réseau, statut des pods)
- `promql/queries.md` : Requêtes PromQL (`rate()`, `avg_over_time()`, `histogram_quantile()`) + comparaison PromQL vs SQL
- `alerts/prometheus-rules.yaml` : Règles d'alerte Prometheus (`HighPodCPUUsage`, `HighPodMemoryUsage`, `PodNotReady`, `HighHTTPErrorRate`)
- `alerts/alertmanager-config.yaml` : Configuration Alertmanager (Slack & Webhook)

## 1. Déploiement Prometheus & Grafana (Helm)
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring \
  -f helm/kube-prometheus-stack-values.yaml
```

## 2. Vérifier les composants
```bash
kubectl get pods -n monitoring
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```

## 3. Appliquer les règles d'alerte & tester
```bash
kubectl apply -f alerts/prometheus-rules.yaml

# Simuler une charge CPU pour déclencher HighPodCPUUsage
kubectl run cpu-stress --image=busybox --restart=Never -- /bin/sh -c "while true; do :; done"
```

## 4. Résultats observés (k3s + kube-prometheus-stack)
- **Grafana (`Kubernetes / Compute Resources / Cluster`)** : CPU Utilisation `72.4%`, Memory Utilisation `91.9%`, Network Receive/Transmit actifs.
- **Prometheus Alerts** : `HighPodCPUUsage` **FIRING** sur `pod="cpu-stress"` (`0.838 > 0.8`), `PodNotReady` **FIRING**.
- **PromQL Graph** : `sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod)` avec pic `cpu-stress` > `0.85`.
