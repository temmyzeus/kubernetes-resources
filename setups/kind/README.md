# Setup Kind Cluster

```shell
kind create cluster --retain --config setups/kind/kind-config-k8s-v1.37.0.yaml
```
![alt text](../../artifacts/images/image_3.png)

During setup, I ran into an error. This error was resolved by increasing `inotify` maximum limits.
```shell
sysctl fs.inotify.max_user_instances fs.inotify.max_user_watches

sudo sysctl fs.inotify.max_user_watches=524288
sudo sysctl fs.inotify.max_user_instances=512
```
