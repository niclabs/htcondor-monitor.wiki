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
You can use these options to specify the address and port the exporter should use, and also the address of the condor collector to query.

## Running with uWSGI

In order to run using uwsgi simple execute `uwsgi -w exporter --http-socket <address>:<port>`, if you are using a virtualenv add the option `-H <venv_location>`.
As in the previous mode, you can set the address and port through commandline options. To set the collector address, edit the `Config.py` file located in the `exporter` package, if you don't the collector address defaults to localhost.

You can use uWSGI to run the exporter in the background and configure it to run on system startup. To do this, create a `condor-exporter.ini` file with the following content:
```
# the base directory (full path)
chdir           = /full/path/to/CondorExporter
# module with the wsgi file
module          = exporter
# the virtualenv (full path)
home            = /full/path/to/venv

# process-related settings
# master
master          = true
# maximum number of worker processes
processes       = 1
http-socket     = <address>:<port>
# clear environment on exit
vacuum          = true
```
You can test the ini file works correctly by running it with wsgi `wsgi --ini condor-exporter.ini`.
Now to configure wsgi to run the exporter on startup, first create a uwsgi.service file with the following content:
```
[Unit]
Description=uWSGI Emperor service

[Service]
ExecStartPre=/bin/bash -c 'mkdir -p /run/uwsgi'
ExecStart=/usr/bin/uwsgi --emperor /etc/uwsgi/sites
Restart=always
KillSignal=SIGQUIT
Type=notify
NotifyAccess=all

[Install]
WantedBy=multi-user.target
``` 
Create the directory `/etc/uwsgi/sites` if it doesn't exist already `mkdir -p /etc/uwsgi/sites`. Create a link to your ini file `ln -s /etc/uwsgi/sites/condor-exporter.ini /full/path/to/condor-exporter.ini`. Then create a link to your service file `ln -s /etc/systemd/system/uwsgi.service /full/path/to/uwsgi.service`.

Once the two files are linked simply start the uwsgi service with `systemctl start uwsgi.service`. And configure it to run on startup with `systemctl enable uwsgi.service`.
