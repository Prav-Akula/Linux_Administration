### Day 2/7: Linux Administration- Managing File Permissions and Troubleshooting Logs

### Scenario:
A developer reports that the application is failing after deployment.
As a DevOps engineer, you connect to the Linux server and investigate the issue.

### 1. Locate application log files.
```
find /var/log/myapp -type f -name "*.log"
```
### 2. Search for application errors.
```
grep -in "error" /var/log/myapp/application.log
```
Example output:
25: ERROR Database connection failed. 
26: ERROR Access denied for database user.
The logs indicate a possible database authentication issue.

### 3. Investigate database configuration.
For a Java/Spring Boot application, database settings may be stored in application.properties.
```
grep -i "spring.datasource" /opt/myapp/application.properties
```
This helps locate database-related configuration. Never expose passwords or secrets in logs or shared terminal output.

### 4. Check configuration file permissions.
```
ls -l /opt/myapp/application.properties
```
Example output:
-rw------- 1 root root 120 Dec 9 03:24 application.properties
The file belongs to root, and appuser does not have permission to read it.

### 5. Create a group and add appuser to the group.
```
sudo groupadd appgroup
sudo usermod -aG appgroup appuser
```
### 6. Change group ownership and permissions.
```
sudo chown root:appgroup /opt/myapp/application.properties
sudo chmod 640 /opt/myapp/application.properties
```
Verify the changes:
ls -l /opt/myapp/application.properties

Expected output:
-rw-r----- 0 root appgroup 120 Dec 9 03:24 application.properties

Now:
Root has read and write access.
Members of appgroup have read access.
Other users have no access.

### 7. Verify appuser can read the file.
```
sudo -u appuser cat /opt/myapp/application.properties
```
The command should display the file contents if appuser has the required group membership and directory access.

Key takeaway:
Troubleshooting in Linux is not just about checking logs. It also involves identifying configuration issues, understanding file ownership, managing permissions, and ensuring applications have the access they need.
Always follow the principle of least privilege. Never use chmod 777 as a shortcut to fix permission issues.