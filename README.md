# URL Shortener GitOps

Dieses Repository enthaelt die Kubernetes YAML Dateien fuer das
`url-shortener` Projekt.

Der Anwendungscode liegt im separaten Repository `url-shortener`. Dieses
GitOps Repository beschreibt nur den gewuenschten Zustand im Kubernetes Cluster.

## Komponenten

- Namespace `url-shortener`
- MariaDB Deployment mit PersistentVolumeClaim
- Keeper Deployment und interner ClusterIP Service
- Shorty Deployment und NodePort Service
- Secret fuer lokale Demo-Werte
- ConfigMap fuer die Datenbank-Initialisierung

## Lokal mit Minikube deployen

Die Images muessen vorher in Minikube gebaut werden:

```powershell
minikube image build -t url-shortener-keeper:minikube ../url-shortener/keeper
minikube image build -t url-shortener-shorty:minikube ../url-shortener/shorty
```

Danach kann der Stack deployed werden:

```powershell
kubectl apply -k manifests/
kubectl get pods -n url-shortener
```

Zum Testen auf Windows ist Port-Forwarding am einfachsten:

```powershell
kubectl port-forward svc/shorty 3000:3000 -n url-shortener
```

Dann ist die Anwendung erreichbar unter:

```text
http://127.0.0.1:3000
```

## Aufraeumen

```powershell
kubectl delete namespace url-shortener
```
