# EKS Cluster Setup Guide with eksctl
```shell
# Create cluster with bare minimum configuration
eksctl create cluster --name <cluster name> --region us-east-1 --dry-run=true

# Create a cluster with 2 nodes, each of type t2.small and 10GB volume size, using spot instances
eksctl create cluster --name <cluster name> --region us-east-1 --nodes 2 --node-type t2.small --node-volume-size 10 --spot=true

# Create a cluster using a config file
eksctl create cluster -f cluster-config.yaml

# Create  acluster addon
eksctl create addon

# Delete a cluster
eksctl delete cluster --name <cluster name>

#Either of these 2 commands should work in updating the kubeconfig file
aws eks update-kubeconfig --region us-east-1 --10 name <cluster name>
eksctl utils write-kubeconfig --region us-east-1 --cluster <cluster name>
```

For the reference of the Cluser Config file, refer [here](https://schema.eksctl.io/)
