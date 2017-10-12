# Exporter
The exporter can be run directly using the `CondorExporter.py` script or with uWSGI using the `wsgi.py` script.

## Running directly
The script receives options from command line. To see all the options run `python CondorExporter.py -h`, you should see the following output:

```
usage: CondorExporter.py [-h] [-p PORT] [-a HOST] [-c COLLECTOR]

Run condor exporter to expose metrics for prometheus consumption

optional arguments:
  -h, --help            show this help message and exit
  -p PORT, --port PORT  Specify a port to be used. Defaults to 9118
  -a HOST, --host HOST  Host address to listen on. Defaults to localhost
  -c COLLECTOR, --collector COLLECTOR
                        Condor collector address. Defaults to localhost
```
You can use these options to specify the address and port the exporter whould use, and also the address of the condor collector to query.

## Running with uWSGI

In order to run using uwsgi simple execute `uwsgi -w exporter --http-socket <address>:<port>`, if you are using a virtualenv add the option `-H <venv_location>` 
`

