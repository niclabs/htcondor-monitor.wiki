As previously explained, the monitor consists of a Prometheus server for collecting the metrics exposed by the exporter, and a Grafana server to visualize the metrics. Grafana allows you to create dashboards using queries to Prometheus, the example included in this repository includes three dashboards which we'll describe next.

## Condor Summary

This dashboards gives an overview of the state of the slots in the pool, showing the total amount of slots and machines in the pool and the amount of slots in each state (claimed, unclaimed and owner). The machines sections also shows a table for translating machine names to their respective ips. THe jobs section shows an overview of the jobs currently running, displaying the amount of jobs on each state (running, queued and held):

![Condor SUmmary dashboard](https://raw.githubusercontent.com/niclabs/htcondor-monitor/master/wiki/img/condor_summary.png)

## Machines Detail
This dashboard shows in detail the state of every slot in the pool. For every machine it shows the amount of slots in each state. You can use the `machine` selector on top to query only a specific subset of the current machines, by default it displays all machines in the pool.

![Machines Detail dashboard]( https://raw.githubusercontent.com/niclabs/htcondor-monitor/master/wiki/img/machine_detail.png)

## Jobs Detail 

This dashboard shows in detail the state of execution of jobs on the pool. It shows a graph of the number of jobs running on the pool in the last 6 hours, separated by cluster id. Below the graph it shows for each job cluster, the amount of jobs currently in each state of execution (running, queued, held and completed), as well as the average running time of the completed jobs in the cluster, this last number can be used to estimate the time it will take for the remaining jobs to complete.

![Jobs Detail dashboard](https://raw.githubusercontent.com/niclabs/htcondor-monitor/master/wiki/img/job_detail.png)