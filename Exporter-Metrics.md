# Metrics description

The condor exporter gathers and exposes metrics from the machines and the jobs running on the pool.

For every slot in the pool the exporter exposes metrics relating to it's state. In all the following metrics a value of `1.0` is to represent a slot is in the specified state, and a value of `0.0` to represent that is isn't in that state. For every one of these metric the labels identify a slot, the name of the machine and it's ip address in the pool.

* `condor_slot_activity_idle{address, machine, slot}`: Whether the specified slot on the specified machine is idle.
* `condor_slot_activity_busy{address, machine, slot}`: Whether the specified slot on the specified machine is busy
* `condor_slot_state_owner{address, machine, slot}`: Whether the specified slot on the specified machine is in the owner state, that is, it's being used by the user and will not run any jobs.
* `condor_slot_state_claimed{address, machine, slot}`: Whether the specified slot on the specified machine is in the claimed state, that is, it's running a job.
* `condor_slot_state_unclaimed{address, machine, slot}`: Whether the specified slot on the specified machine is in the unclaimed state, that is, it's available to run jobs.

For every job cluster running on the pool the exporter shows how many jobs are in each state and the jobs' average running time. The labels identify the cluster_id, and the submitter name, an id label is added to globally identify a job cluster on the pool, the id consists of concatenating the cluster_id and the submitter name.  
* `condor_job_state_idle{submitter, cluster, id}`: How many jobs in the cluster are in the idle state, that is, they are queued and waiting for a machine to run.
* `condor_job_state_running{submitter, cluster, id}`: How many jobs in the cluster are in the running state, that is, they are running on a machine in the pool.
* `condor_job_state_held{submitter, cluster, id}`: How many jobs in the cluster are in the held state, that is, they encountered an error during their execution.
* `condor_job_state_completed{submitter, cluster, id}`: How many jobs in the cluster are in the completed state, that is, they completed their execution normally. 
* `condor_job_avg_running_time_seconds{submitter, cluster, id}`: Average time it took the completed jobs in the cluster to finish their execution.

# Metric collection

To understand how metrics are collected let's review the different classes and how they interact. The `CondorCollector` class on the `CondorExporter.py` file of the `exporter package` responsible for collecting collecting the metrics. The class has two dictionaries containing the machines and jobs in the pool, The machines are represented by objects of the `CondorMachine` class, every machine has a dictionary with all it's slots, represented by objects of the `CondorSlot` class. Meanwhile job clusters are represented by objects of the `CondorJobCluster` class, each job cluster has a dictionary containing it's jobs, which are represented by objects of the `CondorJob` class.
The different metrics are represented by objects of the `SlotActivityMetric`, `SlotStateMetric`, `JobStateMetric`, and `JobRunningTimeMetric` classes.

Every time we query the exporter the `CondorCollector` calls the `collect_machine_metrics` and `collect_job_metrics` methods.

The `collect_machine_metrics` method first queries the pool to update the dictionary of machines and slots, then iterates over the machines and asks each machine to update it's metrics with the `update_activity` and `update_state` methods. If you wish to add a new machine metric you should add a new class to the `metrics` package, then add a method to the `CondorMachine` class telling the machine how to update the metric's value and finally calling this new method for every machine in the `CondorCollector` dictionary.

The `collect_job_metrics` is analogous to the previous method, it first queries the pool to update the dictionary of jobs clusters and then iterates over them to ask each one to update it's metrics. The only difference is the method checks if a job cluster is complete, if so it's moved to a separate list of complete clusters, where they are kept (and their metrics exposed) for a while before removing them entirely. This is done because jobs are by definition transitory and otherwise the job metrics list will continuously grow as new jobs are added. If you wish to add new metrics for jobs you should a class to the `metrics` package and add a method to the `CondorJobCluster` class to tell the cluster how to update the metric. Keep in mind these metrics should relate to the job cluster and not to the job itself (a cluster may have an arbitrary number of jobs), if you add a metric instance for every individual job and Prometheus is not designed to handle metrics with high cardinality.