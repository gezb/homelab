# Homelab

- [Homelab](#homelab)
  - [Overview](#overview)
  - [Cluster Deployment steps](#cluster-deployment-steps)
    - [Create required secrets](#create-required-secrets)
    - [Deploy the cluster](#deploy-the-cluster)
    - [Deploy Kube VIP](#deploy-kube-vip)
      - [Join Further Control Plane Nodes](#join-further-control-plane-nodes)
    - [Join Worker Nodes](#join-worker-nodes)
    - [Taint Control Plane nodes](#taint-control-plane-nodes)
      - [Increase CoreDNS replicas to two](#increase-coredns-replicas-to-two)
      - [Deploy ArgoCD](#deploy-argocd)
    - [Kubernetes upgrades](#kubernetes-upgrades)

## Overview

The cluster runs on a Proxmox cluster, multiple Ubuntu VM's running [K3s](https://k3s.io/)

I use [proxmox-csi-plugin](https://github.com/sergelogvinov/proxmox-csi-plugin) to provide block storage to the cluster and because of this I use [proxmox-cloud-controller-manager](https://github.com/sergelogvinov/proxmox-cloud-controller-manager/) to label the nodes needed for the CSI plugin, because of this the cluster bootstrap is more complex than a normal K3s cluster because I need to disable the built in clould controller and provide a few extra labels.

The cluster is managed using GitOps using [ArgoCD](https://argo-cd.readthedocs.io/en/stable/)

## Cluster Deployment steps

### Create required secrets

`secrets/doppler-secret.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: doppler-token-auth-api
  namespace: external-secrets
stringData:
  dopplerToken: TOKEN HERE
```

### Deploy the cluster

1. Start the first control plane node:

    ```bash
    curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=VERSION sh -s - \
    --cluster-init --token YOUR_JOIN_TOKEN --tls-san LOADBALANCER_IP \
    --flannel-backend=none \
    --disable-network-policy \
    --disable=traefik \
    --disable=servicelb \
    --disable-cloud-controller \
    --kubelet-arg="cloud-provider=external" \
    --kubelet-arg="node-ip=NODE_IP" \
    --kubelet-arg="provider-id=proxmox://homelab/VM_ID" \
    --kubelet-arg="node-labels=proxmox-vmid=VM_ID"
    ```

    And retrieve the KUBECONFIG file:

    ```bash
    sudo cp /etc/rancher/k3s/k3s.yaml .
    sudo chown user:group k3s.yaml
    ```

    Copy k3a.yaml to `~/.kube/config` and replace `https://127.0.0.1:6443` with `https://NODE_IP:6443`

2. Remove the `node.cloudprovider.kubernetes.io/uninitialized=true:NoSchedule` taint - This would normally be done by the Cloud Controller Manager as part of labeling the nodes but we need to do it manually to get the Proxmox CCM running (We will reset this taint once the CCM is running)

    ```bash
    kubectl taint node <CONTROL-PLANE-NAME> node.cloudprovider.kubernetes.io/uninitialized=true:NoSchedule-
    ```

3. Deploy Cilium CNI

    ```bash
    kubectl kustomize --enable-helm gitops/kube-system/cilium/ | kubectl apply -f -
    ```

    At this point the one control plane node status should go to "Ready"

4. Deploy [External Secrets Operator](https://external-secrets.io/)  - I am using [Doppler](https://www.doppler.com/) to manage my secerts for my cluster and use Extenal Secrets to pull the secrets into the cluster

    ```bash
    kubectl kustomize --enable-helm gitops/external-secrets/external-secrets/ | kubectl create -f -
    # Apply the local secret containing the Doppler API token
    kubectl apply -f secrets/doppler-api-token.yaml
    ```

5. Deploy [proxmox-cloud-controller-manager](https://github.com/sergelogvinov/proxmox-cloud-controller-manager/)

    ```bash
    kubectl kustomize --enable-helm gitops/kube-system/proxmox-cloud-controller-manager/ | kubectl apply -f -
    ```

6. Reset the `node.cloudprovider.kubernetes.io/uninitialized=true:NoSchedule` taint on the node to force the CCM to fully label "k3s-control-plane-1"

    ```bash
    kubectl taint node <CONTROL-PLANE-NAME> node.cloudprovider.kubernetes.io/uninitialized:NoSchedule --overwrite
    ```

    You should then see in the CCM logs the node will be fully labeled.

### Deploy Kube VIP

This gives a floating ip to the control planes, kube config and other nodes should use this address "LOADBALANCER_IP"

```bash
kubectl kustomize --enable-helm gitops/kube-system/kube-vip/ | kubectl apply -f -
```

Check kube-vip works

```bash
curl -k https://LOADBALANCER_IP:6443/ping
```

should return `pong`

Update the kubeconfig, replace `https://NODE_IP:6443` with `https://LOADBALANCER_IP:6443`

#### Join Further Control Plane Nodes

Join the other control plane nodes with the following command

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=<VERSION> K3S_TOKEN=<sudo cat /var/lib/rancher/k3s/server/node-token> sh -s server \
--server https://LOADBALANCER_IP:6443 \
--tls-san LOADBALANCER_IP \
--flannel-backend=none \
--disable-network-policy \
--disable=traefik \
--disable=servicelb \
--disable-cloud-controller \
--kubelet-arg="cloud-provider=external" \
--kubelet-arg="node-ip=NODE_IP" \
--kubelet-arg="provider-id=proxmox://homelab/VM_ID" \
--kubelet-arg="node-labels=proxmox-vmid=VM_ID"
```

### Join Worker Nodes

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION=<VERSION> \
  K3S_URL=https://LOADBALANCER_IP:6443 \
  K3S_TOKEN=<sudo cat /var/lib/rancher/k3s/server/node-token> \
  sh -s - \
  --kubelet-arg="cloud-provider=external" \
  --kubelet-arg="node-ip=NODE_IP" \
  --kubelet-arg="provider-id=proxmox://homelab/VM_ID" \
  --kubelet-arg="node-labels=proxmox-vmid=VM_ID"
  ```

### Taint Control Plane nodes

```bash
 kubectl taint node control-plane-1 control-plane-2 control-plane-3  node-role.kubernetes.io/control-plane:NoSchedule
 ```

#### Increase CoreDNS replicas to two

This is done so that is still avaiable when doing node upgrades

```bash
kubectl edit deployments.apps -n kube-system coredns
```

Update `replicas` to 2

#### Deploy ArgoCD

Now we have the base infrastructure in a good place  we can deploy argocd which will start applying changes from git rather than us applying changes locally

```bash
kubectl kustomize --enable-helm gitops/argocd/argocd/ | kubectl create -f -
```

### Kubernetes upgrades

I use [System Upgrade Controller](https://github.com/rancher/system-upgrade-controller) for upgrades.  

To trigger a upgrades update `server-plan.yaml` and `agent-plan.yaml` in `/gitops/system-upgrade/system-upgrade-controller/resources`  and set version to the required version of K3s and commit. Argo will sync and the controller wil spawn jobs to upgrade K3s