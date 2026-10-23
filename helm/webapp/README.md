# Create the chart directoty is sample files
```shell
helm create webapp
```

```shell
helm install <release_name> <helm_chart_directory>
```

List all help releases
```shell
helm list [-A]
```

Forward local port to port on k8s resource
````shell
kubectl port-forward service/mywebapp 32630:80
```

```shell
kubectl get all
```
