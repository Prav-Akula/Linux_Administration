### Day 3/7: Linux Administration- Service and Package Management
```


Package management is the process of installing, updating, and removing software packages. Service management involves starting, stopping, restarting, and monitoring the applications or background services running on a server.
```


### Scenario:
```
You are setting up an Nginx web server on an AWS EC2 instance running RHEL 9. Nginx is required to serve the application's frontend, but it is not yet installed.
```

```
Let's perform the setup.
```
### 1. Check if Nginx is installed.

    rpm -q nginx



### 2. Install nginx.

    sudo dnf install nginx -y



### 3. Start the Nginx service.

    sudo systemctl start nginx



### 4. Verify service status.

    sudo systemctl status nginx



### 5. Enable Nginx to start automatically after reboot.

    sudo systemctl enable nginx



### 6. Verify the service is listening on its port.

    sudo ss -tulnp | grep :80



### Key takeaway:

Installing software does not automatically mean its service is running. As a DevOps engineer, you need to manage both software packages and their services to ensure applications run reliably.