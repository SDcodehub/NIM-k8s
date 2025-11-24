## NIM Llama3-8B: minimal steps to get the pod running

### 1) Create image pull secret for nvcr.io (auth to pull the image)

Option A (inline):

```bash
kubectl create secret docker-registry ngc-regcred \
  --docker-server=nvcr.io \
  --docker-username='$oauthtoken' \
  --docker-password='YOUR_NGC_API_KEY' \
  -n sagdesai-restricted
```

Option B (safer, avoids shell history):

```bash
read -s NGC_API_KEY && \
kubectl create secret docker-registry ngc-regcred \
  --docker-server=nvcr.io \
  --docker-username='$oauthtoken' \
  --docker-password="$NGC_API_KEY" \
  -n sagdesai-restricted && \
unset NGC_API_KEY
```

### 2) Create runtime secret for weights download (env consumed by NIM)

Option A (inline):

```bash
kubectl create secret generic ngc-api-key -n sagdesai-restricted \
  --from-literal=NGC_API_KEY='YOUR_NGC_API_KEY'
```

Option B (prompt, hidden input):

```bash
read -s -p "NGC API key: " NGC_API_KEY; echo
kubectl create secret generic ngc-api-key -n sagdesai-restricted \
  --from-literal=NGC_API_KEY="$NGC_API_KEY"
unset NGC_API_KEY
```

### 3) Apply the deployment and service

```bash
kubectl apply -f /home/sagdesai/nim.yaml
```

If you just created secrets, restart to pick them up immediately:

```bash
kubectl rollout restart deploy/nim-llm -n sagdesai-restricted
kubectl rollout status deploy/nim-llm -n sagdesai-restricted
```

### 4) Verify pod is Running

```bash
kubectl get pods -n sagdesai-restricted -o wide
kubectl describe pod -n sagdesai-restricted -l app=nim-llm
```

Optional: port-forward and test locally

```bash
kubectl port-forward -n sagdesai-restricted svc/nim-llm 8000:8000
# In another terminal:
curl -sS http://127.0.0.1:8000/v1/models
```

### Notes
- Two pods briefly during updates is normal (RollingUpdate with maxSurge).
- `nim.yaml` uses `emptyDir` for cache to avoid PVC policies; no storage setup needed.
- If you see `CreateContainerConfigError: secret "ngc-api-key" not found`, (re)create step 2 in the same namespace.
kubectl create secret docker-registry ngc-regcred \
  --docker-server=nvcr.io \
  --docker-username='$oauthtoken' \
  --docker-password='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' \
  -n sagdesai-restricted

# Option A: pass inline (shell history will contain it)
kubectl create secret generic ngc-api-key -n sagdesai-restricted \
  --from-literal=NGC_API_KEY='PASTE_YOUR_NGC_API_KEY_HERE'


# Option B: safer, avoids putting token in history
read -s NGC_API_KEY && \
kubectl create secret generic ngc-api-key -n sagdesai-restricted \
  --from-literal=NGC_API_KEY="$NGC_API_KEY" && \
unset NGC_API_KEY

read -s -p "NGC API key: " NGC_API_KEY; echo
kubectl create secret generic ngc-api-key -n sagdesai-restricted \
  --from-literal=NGC_API_KEY="$NGC_API_KEY"
unset NGC_API_KEY