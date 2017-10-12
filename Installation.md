# Requirements
* Python 3
* virtualenv is recommended but not necessary.
* The exporter uses the htcondor daemons to query the pool. So it's necessary to have [HTCondor](https://research.cs.wisc.edu/htcondor/) installed and running.
* Docker is necessaryonly to run the Prometheus and Grafana servers included. If you already have Prometheus and Grafana installed or aren't interested in running them you don't need Docker either.

# Installation
First create a python virtual environment (make sure you are using python3): ```virtualenv venv```

Then activate the environment and install the required python libraries: `. venv/bin/activate && pip install -r requirements.txt` 

That's it!