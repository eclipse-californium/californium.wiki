# Californium as old style unix systemd service

Yes, there are more modern service types out, but I still prefer the plain systemd. It requires some more steps, but it has close to no uncontrolled dependencies and runs very efficiently. Nevertheless, if someone else want to publish an other setup, feel free to contribute it.

## Requirements

As mention above, one of my reasons for using a unix systemd service is, it requires nearly nothing else.
Though Californium is implemented in java without own UI, you need a Java Runtime Environment, headless. The Java Development Kit will do it naturally as well and none headless also. The minimum required version is "1.7". I mainly use "1.8" and "java 11". The installation of that Java depends on your unix distribution. Some came with an already installed java. Therefore first check, if it's already install executing 

```
java -version
```

in a command-line-terminal. If it's already installed, the output will be similar to:

```
openjdk version "1.8.0_265"
OpenJDK Runtime Environment (build 1.8.0_265-8u265-b01-0ubuntu2~18.04-b01)
OpenJDK 64-Bit Server VM (build 25.265-b01, mixed mode)
```

The variant and version may vary, but usually all from java "1.7" on will do it and all variants (jre or jdk, may be headless) will work. If the command fails, the error message usually contains the information what to do. Using Ubuntu 18.04 LTS you may install it with:

```
sudo apt install openjdk-8-jre-headless
```
or
```
sudo apt install openjdk-11-jre-headless
```

and check the result again with `java -version`. If that's done, then copy your californium.jar to the host. If you want to run the cf-plugtest-server, it's the "<californium>/demo-apps/run/cf-plugtest-server-???.jar" (replace the ??? with the version your using, e.g. 3.0.0-RC2). The [cf-plugtest-server-3.0.0-RC2.jar](https://repo.eclipse.org/content/repositories/californium-releases/org/eclipse/californium/cf-plugtest-server/3.0.0-RC2/cf-plugtest-server-3.0.0-RC2.jar) is also available for download.

## Preparation

For a systemd service it's a good practice, to run it as "no root, no login user". Therefore add such a user "cali" to your system.

```
sudo adduser --system --home /home/cali --disabled-login cali
```
 
([Download template to copy lines from](https://raw.githubusercontent.com/eclipse/californium/master/demo-apps/cf-unix-setup/src/main/resources/install.sh) )

Check, if "/home/cali" have been created successfully.
Now move the californium.jar into the "/home/cali" folder using "cf-extplugtest-server-update.jar" as destination

```
sudo mv cf-plugtest-server-???.jar /home/cali/cf-extplugtest-server-update.jar
```

(Don't forget to replace the ??? with your version.)
Create a service configuration file "cali.service"

```
[Unit]
Description=Californium Test Server
BindsTo=network-online.target
After=network-online.target
RequiresMountsFor=/home

[Service]
Type=simple
TasksMax=256
User=cali
WorkingDirectory=/home/cali
Environment="JAR=cf-extplugtest-server.jar"
Environment="ARGS=--no-loopback --store-file=connections.bin --store-max-age=24 --store-password64=TDNLOmJTWi13JUs/YGdvNA=="
Environment="OPTS=-XX:+UseG1GC -Xmx1600m -Dlogback.configurationFile=./logback.xml"
ExecStartPre=/bin/cp -u cf-extplugtest-server-update.jar cf-extplugtest-server.jar
ExecStart=/usr/bin/java $OPTS -jar ${JAR} $ARGS
RestartSec=10
Restart=always
OOMPolicy=stop

[Install]
WantedBy=multi-user.target
```

[Download "cali.service" file](https://raw.githubusercontent.com/eclipse/californium/master/demo-apps/cf-unix-setup/src/main/resources/cali.service)

Depending on the number of connectors, the value of `TasksMax` must be adapted. 
Note: the number of connectors is not the number of connections. A connector can run many connections and doesn't require to use a high number of tasks.  

Adjust the size of the java heap according your needs.
Copy the "cali.service" file into the "/etc/systemd/system" folder. Use 

```
sudo systemctl daemon-reload
```

to update systemd with the new service.

## Handling of the "cali.service"

To start the service, use

```
sudo systemctl start cali
```
 
Using

```
sudo systemctl status cali -n 200
```

you will see the startup logging messages. Or

```
sudo journalctl -n 200 -f -b -u cali
```

for more logging messages.

```
sudo systemctl stop cali
```

will stop the service again.

If you want the service to autostart on boot, use

```
sudo systemctl enable cali
```

to stop that

```
sudo systemctl disable cali
```

## Apply jar updates

Move the updated californium.jar into the "/home/cali" folder using "cf-extplugtest-server-update.jar" as destination

```
sudo mv cf-plugtest-server-???.jar /home/cali/cf-extplugtest-server-update.jar
```

Restart the service

```
sudo systemctl restart cali
```

If "cf-extplugtest-server.jar" is updated in-place when running,  that my cause unintended exceptions, which prevents Californium from successfully gracefull-restart of the dtls state.  Therefore the "cf-extplugtest-server-update.jar" is used for staging and copied to "cf-extplugtest-server.jar" on (re-)starting the service.

## Hardening - already done by systemd

Someone will ask, what must be done to restart the service when it crashes. With systemd that's very easy, it's build in.
   
```
RestartSec=10
Restart=always
OOMPolicy=stop
```

will restart the service after a quiet period of 10 seconds.
