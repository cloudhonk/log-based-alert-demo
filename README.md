## Enable logs based alerts - Loki

### Architecture Overview

Kubernetes Cluster
│
├── Alertmanager → Alert routing & notifications
├── Prometheus → Metrics collection & storage
├── Loki → Log aggregation
├── Promtail → Log shipping agent
└── Grafana → Dashboards & visualization

### Components

1. **Prometheus**: Collects and stores metrics from various sources within the Kubernetes cluster.
2. **Loki**: A log aggregation system designed to store and query logs from applications running in the cluster.
3. **Promtail**: An agent that ships logs from Kubernetes pods to Loki.
4. **Alertmanager**: Manages alerts sent by Prometheus and routes them to the appropriate notification channels.
5. **Grafana**: Provides a user interface for visualizing metrics and logs, and for setting up alerts.

### Setup Instructions

Please follow the blog post [Enable logs based alerts - Loki](https://blog.example.com/enable-logs-based-alerts-loki) for detailed setup instructions.

### Example Alert Rule

```yaml
groups:
  - name: log_alerts
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate({job="your_application"} |= "ERROR" [5m])) by (instance) > 5
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "High error rate detected on {{ $labels.instance }}"
          description: "The application on instance {{ $labels.instance }} has a high error rate."
```

### Conclusion

By integrating Loki with Prometheus and Alertmanager, you can effectively monitor logs and set up alerts based on log patterns. This setup enhances your ability to detect and respond to issues in your Kubernetes applications promptly.

### References

- [Loki Documentation](https://grafana.com/docs/loki/latest/)
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
- [Alertmanager Documentation](https://prometheus.io/docs/alerting/latest/alertmanager/)
