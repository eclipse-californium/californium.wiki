In the last years, [k8s](https://kubernetes.io/) got very common to run applications in the cloud. Though at the begin UDP was rarely supported, this was changed and now many cloud-providers, not all, provide also support for UDP.

A [k8s](https://kubernetes.io/) application is provided as [containers](https://kubernetes.io/docs/concepts/containers) and the maintained and orchestrated by k8s using REST APIs or [kubectl](https://kubernetes.io/docs/reference/kubectl/overview/). 

This page is not intended to be a "step by step" tutorial. It rather provides an overview of steps, which must be followed, usually amended by the tutorial a cloud provider offers to us the managed [k8s](https://kubernetes.io/) there. Some cloud  providers offers also complete tool-chains, so the approach may differ a lot.

# Containers

Using Californium as Container requires some tools to build such a container. One common tool is [docker](https://www.docker.com/). You find [installation instructions here](https://docs.docker.com/engine/install).

Each Container is described by a [Dockerfile](https://github.com/eclipse/californium/blob/master/demo-apps/cf-extplugtest-server/service/Dockerfile). Californium requires a java runtime to be executed, so the easiest way is to start with that in the Dockerfile:

```
FROM docker.io/openjdk:11-jre-slim
```

After that, prepare a folder and copy the Californium jar together with adjusted Californium3???.properties into the Container.

```
RUN mkdir /opt/app
COPY ./service/build ./CaliforniumReceivetest3.properties ./target/cf-extplugtest-server-3.0.0.jar /opt/app/
```

The define the network interface:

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
CMD ["java", "-XX:+UseContainerSupport", "-XX:MaxRAMPercentage=75", "-jar", "./cf-extplugtest-server-3.0.0.jar", "--no-plugtest", "--no-tcp", "--benchmark", "--k8s-dtls-cluster", ":5784;:5884;5884", "--k8s-monitor", ":8080", "--k8s-restore", ":5884"]
```

(See [cf-extplugtest-server](https://github.com/eclipse/californium/tree/master/demo-apps/cf-extplugtest-server) for further details.)

To create the container from that Dockerfile, execute

```
docker build . -f service/Dockerfile
```

assuming, the current directory contains the `CaliforniumReceivetest3.properties` a `service` folder with the Dockerfile, and a `target` folder with the Californium jar. If all works well, you now have a Container in your local docker installation.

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
 
describes the external view: it creates a load-balancer and exposes the ports of the container.  Such a 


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
        - name: KUBECTL_HOST
          valueFrom:
            secretKeyRef:
              name: cf-extserver-config
              key:  kubectl_host
              optional: true
        - name: KUBECTL_NAMESPACE
          valueFrom:
            secretKeyRef:
              name: cf-extserver-config
              key:  kubectl_namespace
              optional: true
        - name: KUBECTL_SELECTOR
          valueFrom:
            secretKeyRef:
              name: cf-extserver-config
              key:  kubectl_selector
              optional: true
        - name: KUBECTL_SELECTOR_LABEL
          valueFrom:
            secretKeyRef:
              name: cf-extserver-config
              key:  kubectl_selector_label
              optional: true
        - name: KUBECTL_NODE_ID
          valueFrom:
            secretKeyRef:
              name: cf-extserver-config
              key:  kubectl_node_id
              optional: true
        - name: DTLS_CID_MGMT_IDENTITY
          valueFrom:
            secretKeyRef:
              name: cf-extserver-config
              key:  dtls_cid_mgmt_identity
              optional: true
        - name: DTLS_CID_MGMT_SECRET_BASE64
          valueFrom:
            secretKeyRef:
              name: cf-extserver-config
              key:  dtls_cid_mgmt_secret_base64
              optional: true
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

 This describes application with some configuration (env), the internal exposed network and how to check the container for readiness. Usually, the container image to load is also contained here.  