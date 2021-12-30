## Deployment

Target jar(s) services 
```
java -jar api-key-service.jar
java -jar settrade-twofa-service.jar

java -jar log-iiis-service.jar
java -jar maybank-device-register-service.jar
java -jar user-info-service.jar
java -jar user-phone-update.jar
```

---
### Deploy api-key-service

1.  Re-config application

**Command**
```sh
cd /maybank_app/api-key-service
nano deployment.json
```
Add following line and save.
```diff
{
  "name": "api-key-service",
  "script": "/usr/bin/java",
  "args": [
+   "-Dlog4j2.formatMsgNoLookups=true"
    "-Dspring.profiles.active=prod",
    "-Dspring.config.location=./",
    "-Dlogging.config=./log4j2.xml",
    "-jar",
    "api-key-service.jar"
  ],
  "exec_interpreter": "",
  "exec_mode": "fork"
}

```

2.  Stop service 

**Command**
```sh
 cd /maybank_app/api-key-service
 sudo pm2 stop api-key-service
```
3.  Start service 

**Command**

```sh
 cd /maybank_app/api-key-service
 sudo pm2 start deployment.json
```

4.  Verify application

**Command**
```sh
# This step expect service "api-key-service" having "online" status
sudo pm2 l

#This step expect JSON response "{"status":"UP"}"
curl http://10.242.20.161:19006/actuator/health
```







---
### Deploy settrade-twofa-service

1.  Re-config application

**Command**
```sh
cd /maybank_app/settrade-twofa-service
nano deployment.json
```
Add following line and save.
```diff
{
  "name": "settrade-twofa-service",
  "script": "/usr/bin/java",
  "args": [
+   "-Dlog4j2.formatMsgNoLookups=true"
    "-Dspring.profiles.active=prod",
    "-Dspring.config.location=./",
    "-Dlogging.config=./log4j2.xml",
    "-jar",
    "settrade-twofa-service.jar"
  ],
  "exec_interpreter": "",
  "exec_mode": "fork"
}

```

2.  Stop service 

**Command**
```sh
 cd /maybank_app/settrade-twofa-service
 sudo pm2 stop settrade-twofa-service
```
3.  Start service 

**Command**

```sh
 cd /maybank_app/settrade-twofa-service
 sudo pm2 start deployment.json
```

4.  Verify application

**Command**
```sh
# This step expect service "settrade-twofa-service" having "online" status
sudo pm2 l

#This step expect JSON response "{"status":"UP"}"
curl http://10.242.20.161:19009/actuator/health
```


---

### Deploy log-iiis-service

1.  Re-config application

**Command**
```sh
cd /maybank_app/log-iiis-service
nano deployment.json
```
Add following line and save.
```diff
{
  "name": "log-iiis-service",
  "script": "/usr/bin/java",
  "args": [
+   "-Dlog4j2.formatMsgNoLookups=true"
    "-Dspring.profiles.active=prod",
    "-Dspring.config.location=./",
    "-Dlogging.config=./log4j2.xml",
    "-jar",
    "log-iiis-service.jar"
  ],
  "exec_interpreter": "",
  "exec_mode": "fork",
  "out_file": "/dev/null",
  "error_file": "/maybank_log/.pm2/log-iiis-service-err.log",
  "pid_file": "/maybank_app/.pm2/log-iiis-service.pid"
}


```

2.  Stop service 

**Command**
```sh
 cd /maybank_app/log-iiis-service
 sudo pm2 stop log-iiis-service
```
3.  Start service 

**Command**

```sh
 cd /maybank_app/log-iiis-service
 sudo pm2 start deployment.json
```

4.  Verify application

**Command**
```sh
# This step expect service "log-iiis-service" having "online" status
sudo pm2 l

#This step expect JSON response "{"status":"UP"}"
curl http://10.242.20.161:19007/actuator/health
```


---




### Deploy maybank-device-register-service

1.  Re-config application

**Command**
```sh
cd /maybank_app/maybank-device-register-service
nano deployment.json
```
Add following line and save.
```diff
{
  "name": "maybank-device-register-service",
  "script": "/usr/bin/java",
  "args": [
+   "-Dlog4j2.formatMsgNoLookups=true"
    "-Dspring.profiles.active=prod",
    "-Dspring.config.location=./",
    "-Dlogging.config=./log4j2.xml",
    "-jar",
    "maybank-device-register-service.jar"
  ],
  "exec_interpreter": "",
  "exec_mode": "fork",
  "out_file": "/dev/null",
  "error_file": "/maybank_log/.pm2/maybank-device-register-service-err.log",
  "pid_file": "/maybank_app/.pm2/maybank-device-register-service.pid"
}
```

2.  Stop service 

**Command**
```sh
 cd /maybank_app/maybank-device-register-service
 sudo pm2 stop maybank-device-register-service
```
3.  Start service 

**Command**

```sh
 cd /maybank_app/maybank-device-register-service
 sudo pm2 start deployment.json
```

4.  Verify application

**Command**
```sh
# This step expect service "maybank-device-register-service" having "online" status
sudo pm2 l

#This step expect JSON response "{"status":"UP"}"
curl http://10.242.20.161:19004/actuator/health
```

---



### Deploy user-info-service

1.  Re-config application

**Command**
```sh
cd /maybank_app/user-info-service
nano deployment.json
```
Add following line and save.
```diff
{
  "name": "user-info-service",
  "script": "/usr/bin/java",
  "args": [
+   "-Dlog4j2.formatMsgNoLookups=true"
    "-Dspring.profiles.active=prod",
    "-Dspring.config.location=./",
    "-Dlogging.config=./log4j2.xml",
    "-jar",
    "user-info-service.jar"
  ],
  "exec_interpreter": "",
  "exec_mode": "fork",
  "out_file": "/dev/null",
  "error_file": "/maybank_log/.pm2/user-info-service-err.log",
  "pid_file": "/maybank_app/.pm2/user-info-service.pid"
}
```

2.  Stop service 

**Command**
```sh
 cd /maybank_app/user-info-service
 sudo pm2 stop user-info-service
```
3.  Start service 

**Command**

```sh
 cd /maybank_app/user-info-service
 sudo pm2 start deployment.json
```

4.  Verify application

**Command**
```sh
# This step expect service "user-info-service" having "online" status
sudo pm2 l

#This step expect JSON response "{"status":"UP"}"
curl http://10.242.20.161:19008/actuator/health
```


---



### Deploy user-phone-update

1.  Re-config application

**Command**
```sh
cd /maybank_app/user-phone-update
nano deployment.json
```
Add following line and save.
```diff
{
  "name": "user-phone-update",
  "script": "/usr/bin/java",
  "args": [
+   "-Dlog4j2.formatMsgNoLookups=true"
    "-Dspring.profiles.active=prod",
    "-Dspring.config.location=./",
    "-Dlogging.config=./log4j2.xml",
    "-jar",
    "user-phone-update.jar"
  ],
  "exec_interpreter": "",
  "exec_mode": "fork",
  "out_file": "/dev/null",
  "error_file": "/maybank_log/.pm2/user-phone-update-err.log",
  "pid_file": "/maybank_app/.pm2/user-phone-update.pid"
}
```

2.  Stop service 

**Command**
```sh
 cd /maybank_app/user-phone-update
 sudo pm2 stop user-phone-update
```
3.  Start service 

**Command**

```sh
 cd /maybank_app/user-phone-update
 sudo pm2 start deployment.json
```

4.  Verify application

**Command**
```sh
# This step expect service "user-phone-update" having "online" status
sudo pm2 l

#This step expect JSON response "{"status":"UP"}"
curl http://10.242.20.161:19005/actuator/health
```
