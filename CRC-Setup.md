This is a set of notes and steps to complete the next steps document.

## Install Dependencies
### CRC
Go [here](https://developers.redhat.com/content-gateway/rest/mirror/pub/openshift-v4/clients/crc/2.19.0) to download CRC.

> [!IMPORTANT]
> We are using an old version of CRC in order to get OpenShift version 4.12, which is the last version that MinIO supports ([link](https://github.com/k8s-operatorhub/community-operators/blob/main/operators/minio-operator/5.0.3/metadata/annotations.yaml))

### OC
```
homebrew install openshift-cli
```

## Configuration
### Create a CRC Instance
Run the following commands
```zsh
crc config set enable-cluster-monitoring true
crc config set memory 23840
crc config set cpus 8
crc config set disk-size 150
```

> [!INFO]
> These are suggested values for running monitoring and other applications on your cluster. If you have more pressing needs you will need to add more, or move to a full cluster

```zsh
crc setup
# crc daemon # this is only required on old versions of crc
crc start
crc login https://api.crc.testing:6443 -u kubeadmin -p {PasswordHere}
```
### Enable User Application Monitoring
Create the following yaml file as `cluster-monitoring-config.yaml`
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: cluster-monitoring-config
  namespace: openshift-monitoring
data:
  config.yaml: |
    enableUserWorkload: true
```

Run the following command to instantiate the object
```fsh
oc apply -f cluster-monitoring-config.yaml
```

## Setup your application
### Write the application
I chose to construct my application in go as it is the most used backend language at RedHat, but feel free to the language of your choice among the available [options](https://prometheus.io/docs/instrumenting/clientlibs/).

My implementation can be found here:
https://github.com/PeterYurkovich/test-go-monitoring

### Build an Image
Create a DOCKERFILE or similar container builder object then run the following sequences of commands
```zsh
podman build -f {YourFileHere} -t {YourTitleHere} --platform linux/amd64
```

>[!INFO]
>The --platform linux/amd64 is only required to allow Mac arm64 architecture to build correctly for a runnable container

Copy the build identifier and use it in the following command
```
podman push {YourLongNumberHere} quay.io/{QuayUsername}/{QuayRepo}:{Tag}
```
You may need to create a repo ahead of time. Ensure your tag follows 0.0.1 format. After you have pushed the item go onto Quay, and tag it as "latest".

### Upload the Application
Create the following yaml file with the name *test-application.yaml*
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: {YourNamespace}
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: {AppName}
  name: {AppName}
  namespace: {YourNamespace}
spec:
  replicas: 1
  selector:
  matchLabels:
    app: {AppName}
  template:
    metadata:
      labels:
        app: {AppName}
    spec:
      containers:
      - image: {ImageLink}
        imagePullPolicy: IfNotPresent
        name: {AppName}
---
apiVersion: v1
kind: Service
metadata:
  labels:
    app: {AppName}
   name: {AppName}
  namespace: {YourNamespace}
spec:
  ports:
  - port: 8080
    protocol: TCP
    targetPort: 8080
    name: web
  selector:
    app: {AppName}
  type: ClusterIP
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  labels:
    k8s-app: {AppName}-monitor
  name: {AppName}-monitor
  namespace: {YourNamespace}
spec:
  endpoints:
  - interval: 30s
    port: web
    scheme: http
  selector:
    matchLabels:
      app: {AppName}
---
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: {AppName}-alert
  namespace: {YourNamespace}
spec:
  groups:
  - name: {AppName}-alert
    rules:
    - alert: {AppName}Alert
      expr: custom_metric_here{job="{AppName}"} - test_application_hellos{job="{AppName}",namespace="{YourNamespace}"} offset 5m > 2
      labels:
        severity: critical
```

> [!WARNING]
> When copy and pasting your repository link from quay ensure that you remove the /repository/ from the url

Run the following commands
```
oc apply -f test-application.yaml
oc console
```

Sign into the console that just popped up using the admin information. Go to **Developer** mode and select the project you just created. Then open the **Topology** tab. 

Ideally your project should be running there fine!

### The Application isn't running there fine
I ran into an `exec format error` when attempting to use my own docker image on this version of CRC. If you have some other error you will need to debug yourself. I want to stress that using a docker repository is the default way you should attempt to add items into the OpenShift, however I did find an interesting workaround to get the application running.

Go to **+Add** and select **Import from Git** then paste the GitHub link to your project in.

> [!INFO]
> We are not using the **+Add** as the default way to load an application due to issues with tagging the created application and deployment correctly, leading to the monitoring service being unable to find it. There may be other ways to allow the service monitor to locate the deployment and service, but I wasn't able to figure it out

Create the deployment, then go to **Builds** and select your new build. Open the **Builds** tab then again select your build. Go to **Logs** then after the build has been pushed, copy the link from the line
```zsh
Successfully pushed image-registry.openshift-image-registry.svc:5000/death/test-go-monitoring@sha256:7e584182c2381312dbb5d43f5fb405eda938711eddd4f3a506c16c74a415bb23
```

You can replace the quay link in your *deployment-and-service.yaml* file with that link, and then run:

```
oc delete -f test-application.yaml
oc apply -f test-application.yaml
```

This will successfully yoink the build of the code, while keeping your ability to tag the deployment through yaml.
### Create a Route
Run the following command

```zsh
oc expose svc {AppName}
```

This will generate a locally accessible route for your application to use. You can also set this up through a yaml config like so:

```yaml
apiVersion: route.openshift.io/v1
kind: Route
metadata:
  name: {AppName}
  namespace: {YourNamespace}
spec:
  host: {AppName}-{YourNamepace}.apps-crc.testing 
  port:
    targetPort: 8080 
  to:
    kind: Service
    name: {AppName}
```

However the host string needs to be specific to the cluster you are attached to. So while this yaml will work for all crc instances it won't work for any non-crc instance.
## Set up Monitoring
Once you are finished go to **Administrator > Observe > Targets** and you should be able to see or search for your new service monitor *(you may need to wait ~2 minutes)*. If you aren't able to see it, then it can't see your application. Try to work through it.
### Check Alert
We set up our alert already, so we can head to **Developer > Observe > Alert** to view our alert. We can see that the alert is set to trigger if there have been 2 visits in 5 minutes.
```promql
test_application_hellos{job="{YourApp}"} - test_application_hellos{job="{YourApp}"} offset 5m > 2
```

We will need to wait for 5 minutes to pass, and visit our application exposed through the route at least twice, but then the alert should show up as firing.
### Create a Dashboard
Create a new yaml file named *dashboard.yaml*
```yaml
kind: ConfigMap
apiVersion: v1
metadata:
  labels:
    console.openshift.io/dashboard: 'true'
    console.openshift.io/odc-dashboard: 'true'
  name: world-dashboard
  namespace: openshift-config-managed
data:
  etcd.json: |-
    {
      "description": "Test Dashboard to load in the hello world metric",
      "editable": true,
      "gnetId": null,
      "hideControls": false,
      "refresh": "10s",
      "panels": [
        {
          "decimals": 0,
          "format": "short",
          "targets": [
            {
              "expr": "test_application_hellos"
            }
          ],
          "title": "Worlds Helloed",
          "type": "singlestat"
        },
        {
          "legend": {
            "show": true
          },
          "stack": true,
          "targets": [
            {
              "expr": "test_application_hellos"
            }
          ],
          "title": "Helloes Over Time",
          "type": "graph"
        }
      ]
    }
```

Then Apply it. This new dashboard should show up under **Administrator > Observe > Dashboards** and **Developer > Observe > Dashboard**.
