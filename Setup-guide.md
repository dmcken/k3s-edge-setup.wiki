# Setup guide:

## Requirements:
* K3S - base
* Longhorn - persistent storage cluster
* Calico - CNI for service / cluster
* Rancher - GUI Management tool

## Installation single node:
1. Install k3s:\
Server:\
`
curl -sfL https://get.k3s.io | K3S_KUBECONFIG_MODE="644" \
    INSTALL_K3S_EXEC="--flannel-backend=none 
    --disable-network-policy 
    --flannel-backend=none
    --disable=traefik
    --cluster-cidr=172.30.0.0/16" 
    sh -
`\
Or add node:\
`
curl -sfL https://get.k3s.io | K3S_URL=https://<server ip of master>:6443 K3S_TOKEN=mytoken sh -
`

2. Install Calico:\
`
Calico install
`


3. Install Longhorn:\
`
kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/master/deploy/longhorn.yaml
`
3. Install Rancher:\
`
To install rancher front end
`

## Installation multi node:
1. Install k3s:\
Server:
```
curl -sfL https://get.k3s.io | K3S_KUBECONFIG_MODE="644" \
    INSTALL_K3S_EXEC="--flannel-backend=none 
    --disable-network-policy 
    --cluster-cidr=172.30.0.0/16" 
    sh -s - server --cluster-init
```

2. Install Calico:
```
kubectl create -f https://projectcalico.docs.tigera.io/manifests/tigera-operator.yaml
kubectl create -f https://projectcalico.docs.tigera.io/manifests/custom-resources.yaml

To check if running:
watch kubectl get pods --all-namespaces
kubectl get nodes -o wide
```

3. Install Longhorn:\
```
kubectl apply -f https://raw.githubusercontent.com/longhorn/longhorn/master/deploy/longhorn.yaml


```

4. Install Rancher:\
```
To install rancher front end
```
