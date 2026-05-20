# Commands Used

## Vagrant Commands

```bash
vagrant up
vagrant ssh
```

## Kubernetes Commands

```bash
kubectl get pods
kubectl get nodes
kubectl get ns
kubectl apply -f deployment.yaml
kubectl get ingress -n sujitha-dev
```

## Docker Commands

```bash
docker --version
docker run hello-world
docker compose version
```

## Azure Commands

```bash
az login
az aks get-credentials --resource-group aks-rg --name aks-cluster
az aks approuting enable --resource-group aks-rg --name aks-cluster
```

## Add executable permission instructions:
```bash
    chmod +x scripts/*.sh
```
Then:
```bash
    ./scripts/install-docker.sh
```