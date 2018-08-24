**NB:** all services should follow these conventions:

- managed by systemd
- live under /opt
- aws instance name = subdomain = user running the process = directory under /opt  

Show continuous logs from service: 

`journalctl --unit-name=<service name>`

i.e. checking wallet-server

`journalctl --unit-name=wallet-server`