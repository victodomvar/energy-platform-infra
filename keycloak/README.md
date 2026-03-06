# Keycloak

Minimal development Keycloak manifests for the existing `security` namespace.

## Apply

```bash
kubectl apply -k keycloak/overlays/dev
```

## Verify

```bash
kubectl get pods -n security
kubectl get svc -n security
```

## Access locally

```bash
kubectl -n security port-forward svc/keycloak 8080:8080
```

Then open `http://localhost:8080` and sign in with:

- username: `admin`
- password: `admin`
