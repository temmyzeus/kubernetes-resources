### Create the chart directory with sample files
```shell
helm create webapp
```

### Install and update helm chart release
```shell
helm install <release_name> <helm_chart_directory>
# Upgrade release after templating
helm upgrade <release_name> <helm_chart_directory>
# Upgrade release after templating with multipe values yaml files
helm upgrade <release_name> <helm_chart_directory> --values <values_yaml_file>
# Make a dry-run of a release, Helps with getting the templates output of the NOTES.txt
helm upgrade webapp-release helm/webapp/ --dry-run=client
```

### Get the output from Helm installation NOTES.txt
```shell
helm get notes <release_name>
# Get for specific revision of release
helm get notes <release_name> -n <namespace> --revision <revision_number>
```

### See history and all reversion of helm chart release
```shell
helm history <release_name>
```

### List all help releases
```shell
helm list [-A]
```

### Forward local port to port on k8s resource
```shell
kubectl port-forward service/mywebapp 32630:80
```

### Show the output of the Helm templates after interpolating the values file
```shell
helm template <release_name> <helm_chart_directory> -f <values_yaml_file>
```

### Get Helm status and details
```shell
helm status <release_name>
helm get manifest <release_name>
kubectl get all
helm get all <release_name>
```
