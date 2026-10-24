# Create the chart directoty is sample files
```shell
helm create webapp
```

```shell
helm install <release_name> <helm_chart_directory>
# Upgrade release after templating
helm upgrade <release_name> <helm_chart_directory>
# Upgrade release after templating with multipe values yaml files
helm upgrade <release_name> <helm_chart_directory> --values <values_yaml_file>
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

```shell
helm template <release_name> <helm_chart_directory> -f <values_yaml_file>
```

```shell
helm status <release_name>
helm get manifest <release_name>
helm get all <release_name>
```
