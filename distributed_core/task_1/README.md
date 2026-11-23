### Commands Used

```shell
docker build --tag temmyzeus/generic-images:distributed-core-v1 .
docker push temmyzeus/generic-images:distributed-core-v1

k create ns distributed-core
k apply -f pod.yaml

k get pods -n distributed-core
k describe pod/task1 -n distributed-core
```

# Observations
1. Container keps failing and the K8s kept bringing the pod backup, causing it to be restarted multiple times (in somewhat of a loop). This is called `CrashLoopBackOff` and it is a common issue in K8s. The pod will keep restarting until the issue is fixed.

`CrashLoopBackOff`: A CrashLoopBackOff status means that a container inside your Kubernetes Pod is crashing repeatedly, and Kubernetes is waiting an increasing amount of time (exponential backoff) before trying to restart it again.
CrashLoopBackOff is not the actual error—it is a symptom. It means the application process inside the container terminated or failed to start, and Kubernetes is throttling restarts (from 10 seconds up to a maximum 5-minute delay) to avoid overloading the node's CPU
