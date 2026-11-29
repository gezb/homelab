# Homelab

## Cluster Deploymennt steps

### Create required secrets

`omni/cluster/bootstrap-yaml/proxmox-ccm-secret`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: ccm-homelab
  namespace: kube-system
stringData:
  token_id: kubernetes@pve!ccm
  token_secret: TOKEN ID HERE
``` 

`omni/cluster/bootstrap-yaml/doppler-secret.yaml`

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: doppler-token-auth-api
  namespace: external-secrets
stringData:
  dopplerToken: TOKEN HERE
```

### Deploy the cluster using omni

```bash
cd omni/cluster/
omnictl cluster template sync  -f talos.yaml --verbose
```
