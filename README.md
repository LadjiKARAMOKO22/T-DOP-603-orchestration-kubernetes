# Bernstein Kubernetes

Deploiement Kubernetes du projet Bernstein sur Google Kubernetes Engine.

La branche de reference du projet est `main`. Les manifests Kubernetes sont appliques depuis cette branche avec `kubectl`.

## Architecture

| Composant | Namespace | Image | Replicas | Role |
| --- | --- | --- | --- | --- |
| `poll` | `default` | `epitechcontent/t-dop-600-poll:k8s` | 2 | Interface de vote, exposee par Traefik sur `poll.dop.io` |
| `redis` | `default` | `redis:5.0` | 1 | File temporaire des votes |
| `worker` | `default` | `epitechcontent/t-dop-600-worker:k8s` | 1 | Consomme Redis et ecrit dans PostgreSQL |
| `postgres` | `default` | `postgres:14` | 1 | Base de donnees persistante |
| `result` | `default` | `epitechcontent/t-dop-600-result:k8s` | 2 | Interface des resultats, exposee par Traefik sur `result.dop.io` |
| `traefik` | `kube-public` | `traefik:2.7` | 2 | Ingress controller et dashboard |
| `cadvisor` | `kube-system` | `gcr.io/cadvisor/cadvisor:latest` | 1 par node | Monitoring des containers |

Les composants repliques utilisent une anti-affinity stricte afin de placer les replicas sur des nodes differents.

## Fichiers attendus

```text
cadvisor.daemonset.yaml
poll.deployment.yaml
poll.ingress.yaml
poll.service.yaml
postgres.configmap.yaml
postgres.deployment.yaml
postgres.secret.yaml
postgres.service.yaml
postgres.volume.yaml
redis.configmap.yaml
redis.deployment.yaml
redis.service.yaml
result.deployment.yaml
result.ingress.yaml
result.service.yaml
traefik.deployment.yaml
traefik.rbac.yaml
traefik.service.yaml
worker.deployment.yaml
```

## Prerequis

Sur Windows PowerShell :

```powershell
gcloud version
kubectl version --client
gke-gcloud-auth-plugin --version
git --version
```

Si `gcloud` n'est pas trouve dans la session PowerShell courante :

```powershell
$env:Path += ";C:\Program Files (x86)\Google\Cloud SDK\google-cloud-sdk\bin"
```

## Recuperer le code depuis main

```powershell
cd D:\Kubernetes
git clone git@github.com:EpitechMscProPromo2028/T-DOP-603-PAR_20.git
cd D:\Kubernetes\T-DOP-603-PAR_20
git switch main
git pull origin main
```

Si le depot est deja clone :

```powershell
cd D:\Kubernetes\T-DOP-603-PAR_20
git switch main
git pull origin main
```

## Connexion au cluster GKE

Cluster utilise :

```text
Project ID: project-39516dd4-8e4b-42f8-b78
Cluster: james-ladji
Zone: europe-west9-a
```

Commandes :

```powershell
gcloud auth login
gcloud config set project project-39516dd4-8e4b-42f8-b78
gcloud container clusters get-credentials james-ladji --zone europe-west9-a --project project-39516dd4-8e4b-42f8-b78
kubectl get nodes -o wide
```

Le cluster doit afficher deux nodes `Ready`.

## Deploiement

Executer les commandes depuis la branche `main` :

```powershell
cd D:\Kubernetes\T-DOP-603-PAR_20
git switch main
git pull origin main
```

Appliquer les manifests dans l'ordre :

```powershell
kubectl apply -f cadvisor.daemonset.yaml

kubectl apply -f postgres.secret.yaml
kubectl apply -f postgres.configmap.yaml
kubectl apply -f postgres.volume.yaml
kubectl apply -f postgres.deployment.yaml
kubectl apply -f postgres.service.yaml

kubectl apply -f redis.configmap.yaml
kubectl apply -f redis.deployment.yaml
kubectl apply -f redis.service.yaml

kubectl apply -f poll.deployment.yaml
kubectl apply -f poll.service.yaml
kubectl apply -f poll.ingress.yaml

kubectl apply -f worker.deployment.yaml

kubectl apply -f result.deployment.yaml
kubectl apply -f result.service.yaml
kubectl apply -f result.ingress.yaml

kubectl apply -f traefik.rbac.yaml
kubectl apply -f traefik.deployment.yaml
kubectl apply -f traefik.service.yaml
```

Creer la table PostgreSQL attendue par l'application :

```powershell
kubectl wait -n default --for=condition=Ready pod -l app=postgres --timeout=300s

$POSTGRES_POD = kubectl get pods -n default -l app=postgres --field-selector=status.phase=Running -o jsonpath='{.items[0].metadata.name}'

kubectl exec -n default $POSTGRES_POD -c postgres -- psql -U poll -d poll -c "CREATE TABLE IF NOT EXISTS votes (id text PRIMARY KEY, vote text NOT NULL);"
```

## Verification Kubernetes

```powershell
kubectl get pods -A
kubectl get svc -A
kubectl get ingress -A
```

Les services applicatifs attendus doivent etre `Running` :

```text
default/poll-deployment
default/redis
default/worker
default/postgres-deployment
default/result
kube-public/traefik
kube-system/cadvisor
```

## Acces HTTP

Traefik expose :

```text
poll/result: NodePort 30021
dashboard:   NodePort 30042
```

Autoriser les NodePorts dans le firewall GCP :

```powershell
gcloud compute firewall-rules create allow-bernstein-nodeports --network default --allow "tcp:30021,tcp:30042" --source-ranges "0.0.0.0/0" --description "Allow Bernstein Kubernetes Traefik NodePorts"
```

Si la regle existe deja, conserver la regle existante.

Recuperer une IP externe de node :

```powershell
kubectl get nodes -o wide
```

Sur Windows, ouvrir le fichier hosts en administrateur :

```powershell
notepad C:\Windows\System32\drivers\etc\hosts
```

Ajouter une ligne avec l'IP externe d'un node :

```text
34.155.75.95 poll.dop.io result.dop.io
```

Puis vider le cache DNS :

```powershell
ipconfig /flushdns
```

Tester dans le navigateur :

```text
http://poll.dop.io:30021
http://result.dop.io:30021
http://34.155.75.95:30042/dashboard/
```

Ne pas tester `http://34.155.75.95:30021` pour l'application : les Ingress routent avec les hosts `poll.dop.io` et `result.dop.io`.

## Tester un vote en ligne de commande

Ce test envoie un vrai vote dans l'application, attend le worker, puis lit PostgreSQL.

```powershell
$NODE_IP = "34.155.75.95"
$session = New-Object Microsoft.PowerShell.Commands.WebRequestSession

Invoke-WebRequest -Uri "http://$NODE_IP:30021/" -Headers @{Host="poll.dop.io"} -WebSession $session -UseBasicParsing | Out-Null
Invoke-WebRequest -Uri "http://$NODE_IP:30021/" -Headers @{Host="poll.dop.io"} -Method Post -Body @{vote="a"} -WebSession $session -UseBasicParsing | Out-Null

Start-Sleep -Seconds 5

$POSTGRES_POD = kubectl get pods -n default -l app=postgres --field-selector=status.phase=Running -o jsonpath='{.items[0].metadata.name}'
kubectl exec -n default $POSTGRES_POD -c postgres -- psql -U poll -d poll -c "SELECT vote, count(*) FROM votes GROUP BY vote ORDER BY vote;"
```

Le vote `a` correspond a `Ansible`.

## Arreter et redemarrer le cluster sans le supprimer

Pour arreter les nodes :

```powershell
gcloud container clusters resize james-ladji --node-pool default-pool --num-nodes 0 --zone europe-west9-a --project project-39516dd4-8e4b-42f8-b78
```

Pour redemarrer le cluster avant une demonstration :

```powershell
gcloud container clusters resize james-ladji --node-pool default-pool --num-nodes 2 --zone europe-west9-a --project project-39516dd4-8e4b-42f8-b78
kubectl get nodes -o wide
kubectl get pods -A
```

Si les IP externes des nodes changent apres redemarrage, mettre a jour le fichier `hosts`.

## Depannage

`404 page not found` sur `http://IP:30021` :

Traefik n'a pas de route pour l'IP brute. Utiliser `http://poll.dop.io:30021` ou `http://result.dop.io:30021` apres configuration du fichier `hosts`.

`gke-gcloud-auth-plugin.exe failed` :

Verifier que Google Cloud CLI est dans le `PATH` :

```powershell
$env:Path += ";C:\Program Files (x86)\Google\Cloud SDK\google-cloud-sdk\bin"
gcloud version
gke-gcloud-auth-plugin --version
```

PostgreSQL en `Error` au demarrage :

Le manifest monte le volume PostgreSQL sur `/var/lib/postgresql/data` avec `subPath: pgdata` pour eviter l'initialisation dans la racine du disque persistant. Reappliquer le deployment depuis `main` :

```powershell
git switch main
git pull origin main
kubectl apply -f postgres.deployment.yaml
kubectl rollout status deployment/postgres-deployment -n default --timeout=300s
```

Rollout bloque sur `poll`, `result` ou `traefik` :

Les deployments utilisent `maxSurge: 0` et `maxUnavailable: 1` pour rester compatibles avec l'anti-affinity stricte sur deux nodes. Reappliquer depuis `main` :

```powershell
kubectl apply -f poll.deployment.yaml
kubectl apply -f result.deployment.yaml
kubectl apply -f traefik.deployment.yaml
```
