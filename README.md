# helmcodebase

> helm create helloworld     # whatever the name of your project Create the project

> cd helloworld       # move to the project directory to update yaml files

> cd ..       # to get back to the root directory

> helm install myhelloworld helloworld       # To install the project 

> helm list -a        # To list the helm chart

> kubectl get service   # To list the service
myhelloworld   NodePort    10.97.137.182   <none>        80:32606/TCP   3m32s

> hostname -I      # To get the host name
or ifconfig en0  # on a mac

> microk8s dashboard proxy

> helm ls -n cert-manager

> helm uninstall myhelloworld      # To uninstall the project

kubectl create ns challenge

helm install my-kps oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack --namespace challenge

helm uninstall my-kps -n challenge

kubectl --namespace challenge get pods -l "release=my-kps"

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo update

helm search repo prometheus-community/kube-prometheus-stack

kubectl --namespace challenge get secrets my-kps-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo

export POD_NAME=$(kubectl --namespace challenge get pod -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=my-kps" -oname)
  kubectl --namespace challenge port-forward $POD_NAME 3000

helm show chart jetstack/cert-manager

helm create first-chart

cd first-chart

helm install first-chart .

kubectl get cm

kubectl describe cm first-chart-configmap

helm upgrade first-chart .

echo -n 'admin' | base64

echo -n 'password' | base64

helm template first-chart .

helm upgrade first-chart .

kubectl get secrets

kubectl describe secret first-secret

helm history first-chart

helm rollback first-chart

helm package mychart

helm install my-release-name ./mychart

helm upgrade --install \
  --create-namespace \
  --namespace testkube \
  -f values.yaml \
  my-release-name ./mychart

kubectl get pods
kubectl get services
kubectl get deployments
kubectl get ingress

# Render templates without installing
helm template my-release-name ./mychart --debug

# Validate chart syntax
helm lint ./mychart

# Dry run installation
helm install my-release-name ./mychart --dry-run --debug


$ helm repo add bitnami https://charts.bitnami.com/bitnami

$ helm search hub bitnami # Searchs the artifact hub

$ helm search repo bitnami

$ helm repo add brigade https://brigadecore.github.io/charts

$ helm repo update              # Make sure we get the latest list of charts
$ helm install bitnami/mysql --generate-name

$ helm get -h

$ helm rollback

$ helm status package_name

https://helm.sh/docs/intro/CheatSheet

