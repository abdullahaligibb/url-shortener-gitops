# URL Shortener GitOps

Dieses Repository enthält die Kubernetes YAML Dateien für das
`url-shortener` Projekt.

Der Anwendungscode liegt im separaten Repository `url-shortener`. Dieses
GitOps Repository beschreibt nur den gewünschten Zustand im Kubernetes Cluster.

## Komponenten

- Namespace `url-shortener`
- MariaDB Deployment mit PersistentVolumeClaim
- Keeper Deployment und interner ClusterIP Service
- Shorty Deployment und NodePort Service
- Secret muss lokal oder über ein Secret-Tool erstellt werden
- ConfigMap für die Datenbank-Initialisierung

## Lokal mit Minikube deployen

Die Images müssen vorher in Minikube gebaut werden. Das Ingress Addon wird
ebenfalls gebraucht:

```powershell
minikube addons enable ingress
minikube image build -t url-shortener-keeper:minikube ../url-shortener/keeper
minikube image build -t url-shortener-shorty:minikube ../url-shortener/shorty
```

Danach kann der Stack deployed werden:

```powershell
kubectl apply -f manifests/namespace.yaml
Copy-Item manifests/secret.yaml.example manifests/secret.yaml
# Danach in manifests/secret.yaml lokale Werte setzen.
kubectl apply -f manifests/secret.yaml
kubectl apply -k manifests/
kubectl get pods -n url-shortener
kubectl get ingress -n url-shortener
```

## Deployment mit ArgoCD

ArgoCD wird in Minikube im Namespace `argocd` installiert. Danach kann die
Application angewendet werden:

```powershell
kubectl create namespace argocd
kubectl apply --server-side -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl apply -f argocd/url-shortener-application.yaml
```

ArgoCD liest dann dieses GitOps Repository und synchronisiert den Pfad
`manifests/` in den Cluster. Änderungen an den YAML Dateien werden dadurch zum
gewünschten Zustand des Clusters.

Das Secret `url-shortener-secrets` wird nicht von ArgoCD aus Git verwaltet,
damit keine Passwörter im Repository liegen. Es muss vorher lokal im Cluster
erstellt werden.

Zum Testen auf Windows ist Port-Forwarding am einfachsten:

```powershell
kubectl port-forward svc/shorty 3000:3000 -n url-shortener
```

Dann ist die Anwendung erreichbar unter:

```text
http://127.0.0.1:3000
```

Der Ingress verwendet den Host `url-shortener.local`. Dieser Host muss lokal auf
die Minikube IP zeigen, wenn man die App über Ingress testen will.

## Aufräumen

```powershell
kubectl delete namespace url-shortener
```
