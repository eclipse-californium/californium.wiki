In the last years, [k8s](https://kubernetes.io/) got very common to run applications in the cloud. Though at the begin UDP was rarely supported, this was changed and now many cloud-providers, not all, provide also support for UDP.

A [k8s](https://kubernetes.io/) application is provided as [containers](https://kubernetes.io/docs/concepts/containers) and the maintained and orchestrated by k8s using REST APIs or [kubectl](https://kubernetes.io/docs/reference/kubectl/overview/). 

This page is not intended to be a "step by step" tutorial. It rather provides an overview of steps, which must be followed, usually amended by the tutorial a cloud provider offers to us the managed [k8s](https://kubernetes.io/) there. Some cloud  providers offers also complete tool-chains, so the approach may differ a lot.

# Container Images

Using Californium as Container requires some tools to build a container image. One common tool is [docker](https://www.docker.com/). You find [installation instructions here](https://docs.docker.com/engine/install).

Each Container image is described by a [Dockerfile](https://github.com/eclipse/californium/blob/master/demo-apps/cf-extplugtest-server/service/Dockerfile). Californium requires a java runtime to be executed, so the easiest way is to start with that in the Dockerfile:

```
FROM docker.io/openjdk:11-jre-slim
```

After that, a folder is prepared and the Californium jar together with adjusted Californium3???.properties and a file with the build-number ".service/build" is copied into the Container's prepared folder.

```
RUN mkdir /opt/app
COPY ./service/build ./CaliforniumReceivetest3.properties /opt/app/
COPY ./target/cf-extplugtest-server-3.0.0.jar /opt/app/cf-extplugtest-server.jar
```

Then define the network interface:

```
#EXPOSE 5683/udp
#EXPOSE 5683/tcp
#EXPOSE 5684/udp
#EXPOSE 5684/tcp
EXPOSE 5783/udp
#EXPOSE 5783/tcp
EXPOSE 5784/udp
#EXPOSE 5784/tcp
EXPOSE 5884/udp
EXPOSE 5884/tcp
EXPOSE 8080/tcp
```

CoAP uses `5683` and `5684` as default ports. The main protocol is `UDP`, `TCP` is only implemented experimental.
The examples only exposes  `5783/udp` and `5784/udp`, because the extended-plugtest-server is listening on these interfaces.
`5884/udp` is used for Californium internal CID cluster support, `5884/tcp` to download credentials for dtls graceful restart.
And `8080/tcp` used by k8s for liveness and readiness checks.

Finally, the java process is started with

```
WORKDIR /opt/app
CMD ["java", "-XX:+UseContainerSupport", "-XX:MaxRAMPercentage=75", "-jar", "./cf-extplugtest-server.jar", "--no-plugtest", "--no-tcp", "--benchmark", "--k8s-dtls-cluster", ":5784;:5884;5884", "--k8s-monitor", ":8080", "--k8s-restore", ":5884"]
```

(See [cf-extplugtest-server](https://github.com/eclipse/californium/tree/master/demo-apps/cf-extplugtest-server) for further details.)

To create the container from that Dockerfile, execute

```
> docker build . -t cf-extserver-jdk11-slim -f service/Dockerfile
```

assuming, the current directory contains the `CaliforniumReceivetest3.properties` a `service` folder with the Dockerfile, and a `target` folder with the Californium jar. If all works well, you now have a Container in your local docker installation.

```
> docker images

REPOSITORY                TAG           IMAGE ID       CREATED              SIZE
cf-extserver-jdk11-slim   3.1.0.3       c0d6a1759bb1   About a minute ago   234MB
openjdk                   11-jre-slim   8f0967480f22   13 days ago          228MB

```

# k8s

Depending on your usage, you may install a local k8s implementation, e.g. [minikube](https://kubernetes.io/de/docs/setup/minikube/) or [microk8s](https://microk8s.io/). Or you use a managed k8s of your cloud provider.

To deploy your application then on a k8s, you may use [kubectl](https://kubernetes.io/docs/reference/kubectl/overview/) to apply the descriptions of several components. Starting with the service itself,

```
apiVersion: v1
kind: Service
metadata:
  name: cf-extserver
spec:
  selector:
    app: cf-extserver
  type: LoadBalancer
  externalTrafficPolicy: Local
  ports: 
  - name: coap2
    port: 5783
    targetPort: cf-coap2
    nodePort: 30783
    protocol: UDP
  - name: coaps2
    port: 5784
    targetPort: cf-coaps2
    nodePort: 30784
    protocol: UDP
```

(See [k8s](https://github.com/eclipse/californium/blob/master/demo-apps/cf-extplugtest-server/service/k8s.yaml).)
 
describes the external view: it creates a load-balancer and exposes the ports of the container.  Such a description is "applied" to k8s using 

```
> kubectl apply -f k8s.yaml
```

To define the application, a deployment is used

```
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: cf-extserver-a
  labels:
    app: cf-extserver
spec:
  replicas: 2
  podManagementPolicy: "Parallel"
  selector:
    matchLabels:
      app: cf-extserver
  serviceName: "cf-extserver"
  template:
    metadata:
      labels:
        app: cf-extserver
        initialDtlsClusterNodes: "2"
    spec:
      topologySpreadConstraints:
      - maxSkew: 1
        topologyKey: kubernetes.io/hostname
        whenUnsatisfiable: DoNotSchedule
        labelSelector:
          matchLabels:
            app: cf-extserver
      containers:
      - name: cf-extserver
        volumeMounts:
        - name: cf-extserver-config-files
          mountPath: "/etc/certs"
          readOnly: true
        env:
        - name: KUBECTL_TOKEN
          valueFrom:
            secretKeyRef:
              name: cf-extserver-config
              key:  kubectl_token
              optional: true
              ...
        ports:
        - name: cf-coap2
          containerPort: 5783
          protocol: UDP
        - name: cf-coaps2
          containerPort: 5784
          protocol: UDP
        - name: cf-coaps-mgmt
          containerPort: 5884
          protocol: UDP
        - name: cf-http-monitor
          containerPort: 8080
          protocol: TCP
        - name: cf-https-mgmt
          containerPort: 5884
          protocol: TCP
        readinessProbe:
          httpGet:
            path: /ready
            port: cf-http-monitor
          initialDelaySeconds: 3
          periodSeconds: 1
      volumes:
      - name: cf-extserver-config-files
        secret:
          secretName: cf-extserver-config
 ```

(See [k8sa](https://github.com/eclipse/californium/blob/master/demo-apps/cf-extplugtest-server/service/k8sa.yaml).)

 This describes the application with some configuration (env), the internal exposed network and how to check the container for readiness. Usually, the container image to load is also contained here. But in the example service the image is applied separate to the deployment. The description of the deployment is also applied.

```
> kubectl apply -f k8sa.yaml
```

# Container Registry

Before we apply the container image to be used for the deployment, one important step is to push that to a accessible  container registry. A k8s cloud service will not be able to load such a container from your local machine.

Usually cloud provider offers you a container registry as well. And it may be considered, that the configuration is easier, if you use that provided registry of your provider.

The first step to use such a cloud container registry is to login.

```
> docker login <cloud-registry>
```

The second step is to tag the container image for the cloud registry.

```
> docker image tag cf-extserver-jdk11-slim   <cloud-registry>/cf-extserver-jdk11-slim
```

That creates a tag, which includes the destination registry as well. Now push that image to the cloud-registry

```
> docker push <cloud-registry>/cf-extserver-jdk11-slim

The push refers to repository [<cloud-registry>/cf-extserver-jdk11-slim]
a4755a33520c: Pushing [==========================================>        ]  4.982MB/5.814MB
91fcaa0388e6: Pushed 
0ad9879de3af: Layer already exists 
...
```

It's also possible to build and tag in one step:

```
> docker build . -t <cloud-registry>/cf-extserver-jdk11-slim -f service/Dockerfile
```

# k8s access Container Registry

Now the container image is pushed in the cloud-registry, the k8s deployment .  
