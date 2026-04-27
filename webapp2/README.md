# Create Helm Template
- helm create webapp

# Update Helm Template
- helm upgrade mywebapp-release-prod webapp/ --values webapp/values-prod.yaml -f webapp.values-prod (command may not work)
- helm ls

# Deployment without ArgoCD
- kubectl create namespace prod

helm install mywebapp-release-prod webapp/ --values webapp/values-prod.yaml -f webapp/values-prod.yaml -n prod

## Using Port Forwarding
- helm ls --all-namespaces
- kubectl port-forward service/myhelmapp 8888:80 -n dev (http://127.0.0.1:8888/)

# Deployment with ArgoCD

Create a namespace for ArgoCD:

```bash
kubectl create namespace argocd
```

Install ArgoCD components:

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## Accessing ArgoCD

### Port Forwarding
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```
- The API server can then be accessed using https://localhost:8080

### Load Balancer (TBD)

### Ingress (TBD)

## Logging in with CLI

1. argocd admin initial-password -n argocd
- How would I use without needed initial password?
- How would I add security to this?

2. argocd login 127.0.0.1:8080 (using port forwarding)

kubectl create namespace prod

argocd repo add https://gitlab.core.sapns2.us/scs-sei-internal/repo-daniel-env.git \
  --username <username-or-any-string> \
  --password <your-PAT-or-token>

argocd app create dev1 \
--repo https://gitlab.core.sapns2.us/scs-sei-internal/repo-daniel-env.git \
--path webapp --dest-server https://kubernetes.default.svc \
--dest-namespace prod \
--values values-prod.yaml

### Helpful Commands
- argocd app list
- argocd app sync argocd/<name of n>
- kubectl create namespace prod

- argocd app diff argocd/<name of app>
- argocd app history argocd/<name of app>
- argocd app rollback argocd/<name of app> <rollback id number>

- argocd app get argocd/<name of app>
- argocd app logs argocd/<name of app>

- argocd app set argocd/<name of app>




-----

# Further Information

*-n is a good practice to make sure your Helm release is in the same namespace as the kubernetes resources your are deploying

- how to create own helm charts
- allowing to deploy your kubernetes application in a single command

1. how to generate a helm chart
2. files and folder structure and get into Helm templating, which allows to deploy your kubernetes application with different values
3. helpful when trying to customize Helm charts for different environments like Dev, Staging, and Production

charts folder: 
- if your chart has any dependencies on other charts (not somthign you really get into until you make more complicated charts)

chart.yaml: 
- contain all thei nformation about our Helm chart
- dont have to worry too much about other than 
    - giving it a name
    - and incrementing the version number as you make changes in the future

values.yaml:
- the configuration for your Helm chart

templates:
- where you will put most of your stuff in

How to ouput some configuration information for the user when they install your Helm app

## ArgoCD + Helm
- It is common to have one argoCD server deploying to multiple clusters

config maps
- config maps should be treated as immutable objects, which means you shouldn't be updating them but you should be creating a new version of them instead
- kustomized takes care of this with the concept of config map generators. But when it comes to helm you need to tkae care of this yourself

Correct way for Helm
- go into the values.yaml file and not only update the onfiguration value but update the configuration map name as well