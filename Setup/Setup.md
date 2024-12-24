# Install Rancher

Download Rancher Desktop from https://rancherdesktop.io/

## Install Rancher
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/0f0540dc133b877e24f667c5cb4afaa2.png)
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/fb3166bde92c062570d1701cc0cb2805.png)
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/91fa91cf85e1e3d31f1376057f2e0a9b.png)
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/6aefe490f0849247ad92374e23a60f0d.png)

Restart your desktop

## Configure Rancher
Set Dockerd as container engine
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/4326a6b3544b6afce37a6ae2981ff2de.png)

Enable Kubernetes
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/2803b41af03afa43031a0324f9b45b77.png)

Open a command prompt and enter command
```bash
kubectl get pods --namespace kube-system
```

This verifies if the kubernetes cluster is up and running
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/f0d5dbf7028b705a4cf0757f45abb635.png)

## Setup Spark Proxy and Jupyter Notebooks

Use the example lighter.yml file to deploy lighter services.

```bash
kubectl apply -f spark-notebooks/lighter.yml 
```

```bash
kubectl apply -f spark-notebooks/jupyterlab.yml 
```


## Install NGINX

Make sure Traefik is disabled in Rancher Desktop
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/23ebd6ef6d0a8102dd9fd136175166e5.png)

Install Nginx Helm Chart

helm upgrade --install ingress-nginx ingress-nginx  --repo https://kubernetes.github.io/ingress-nginx  --namespace ingress-nginx --create-namespace

## Configure ingresses for jupyter and lighter

```bash
kubectl apply -f spark-notebooks/nginx/lighter-nginx.yml 
```

```bash
kubectl apply -f spark-notebooks/nginx/jupyterlab-nginx.yml
```

## Validate Jupyter and Lighter

Open your browser and go to the jupyter address:

http://demo.localdev.me/jupyterlab

JupyterLab should be available
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/jupyterlab-home.png)

Open your browser and go to the lighter address:

http://demo.localdev.me/lighter

Lighter should be available:
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/lighter-home.png)

## Copy Kube Config from home directory
Run the copy-kube-config powershell script
```pwsh
./copy-kube-config.ps1
```

## Open VSCode

### Install dependencies
Install Dev Containers extension to work with Development Containers in vscode
![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/devcontainer-extension.png)

### Open Command Palette and Build Dev Container

![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/devcontainer-build.png)

Wait until building is ready and validate dev container

![](https://raw.githubusercontent.com/wiki/TheScriptingGuy/little-spark/_resources/validation-dev-container.png)