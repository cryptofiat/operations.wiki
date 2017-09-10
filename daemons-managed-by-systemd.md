All generic and custom service daemons in production should be run by systemd.

# Current list of services

wallet.euro2.ee
- wallet-server
- reference-store
- sprayer-bot
- mysql
- apache

id.euro2.ee
- account-identity-mapper
- mysql
- apache

parity-big.euro2.ee
- parity

teller.euro2.ee
- banking-gateway

# HOWTO manage a service via systemd

- create a service configuration file in `/etc/systemd/system/`

    `touch repo-name.service`

- use this boilerplate content for the initial service configuration file

    [Unit]
    Description=euro 2.0 service name  
      
    [Service]  
    Environment="key:value"  
    User=username  
    WorkingDirectory=/path/to/working/directory  
    ExecStart=/path/to/executable parameters  
    TimeoutStopSec=10  
    Restart=on-failure  
    RestartSec=5  
      
    [Install]  
    WantedBy=multi-user.target  

- after adding or editing a service configuration file, always reload the systemd daemon

    `sudo systemctl daemon-reload`

- enable/disable service on boot

    `sudo systemctl enable/disable service-name`

- control the service like so

    `sudo systemctl start/stop/status service-name`

- check service logs (STDOUT, STDERR) like so

    `sudo journalctl -r --unit service-name`