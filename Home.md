Welcome to the htcondor-monitor wiki!

This repository includes an exporter written in Python to expose htcondor metrics to be consumed by Prometheus.
It also includes a working demo of a monitoring system composed of the condor exporter, a Prometheus server to collect metrics and a Grafana server to visualize them.

This exporter is intended to monitor small and medium sized pools consisting of at most a couple dozen machines, this limitation is due to the nature of Prometheus metrics, which expect a low cardinality, that is, not too many metrics with the same name and different labels. If your pool is larger you should consider using a different engine to collect and store metrics such as a specialized time series database.

Use the sidebar to navigate to the installation and running instructions, or to the documentation.