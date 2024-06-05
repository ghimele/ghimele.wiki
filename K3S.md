# K3S

This is my notes to install and configure K3S Kubernetes cluster on Ubuntu 22.04.

- [K3S](#k3s)
  - [Resources](#resources)
  - [Installation](#installation)
    - [Update System Packages](#update-system-packages)
    - [Install Required Tools](#install-required-tools)
    - [Disable Ubuntu firewall](#disable-ubuntu-firewall)
    - [Install K3s Kubernetes Cluster](#install-k3s-kubernetes-cluster)
    - [Configure Kubectl](#configure-kubectl)
    - [Install Helm](#install-helm)
    - [Reinstall Traefik Proxy](#reinstall-traefik-proxy)
    - [Exposing the Traefik dashboard](#exposing-the-traefik-dashboard)
    - [Install cert-manager](#install-cert-manager)
      - [Create a ClusterIssuer](#create-a-clusterissuer)
        - [Reusing an ACME Account](#reusing-an-acme-account)
        - [Generate a Certificate For the Dashboard](#generate-a-certificate-for-the-dashboard)


## Resources
I've used the following resources:

[K3S Docs](https://docs.k3s.io/)
It is the main documentation for K3S

[Kubernetes Documentation](https://kubernetes.io/docs/home/)
It is the main Kubernetes Documentation

[Helm Documentation](https://helm.sh/docs/)

[Install Traefik](https://doc.traefik.io/traefik/getting-started/install-traefik/#use-the-helm-chart)

[Install cert-manager](https://cert-manager.io/docs/installation/)

[Master Traefik Proxy with K3s](https://academy.traefik.io/courses/take/master-traefik-proxy-with-k3s/texts/33256666-customize-traefik-with-the-helmchart-custom-resource)
It is a great free online course

[Install Single Node K3s](https://thriveread.com/installing-k3s-kubernetes-cluster-on-ubuntu/)

[Troubleshooting k3s](https://medium.com/@ggerritsen/troubleshooting-k3s-36e7b544d000)

[Using Traefik and Letsencrypt with k3s Kubernetes](https://adamtheautomator.com/letsencrypt-with-k3s-kubernetes/)

[How to View Kubernetes Pod Logs With Kubectl](https://www.howtogeek.com/devops/how-to-view-kubernetes-pod-logs-with-kubectl/)

## Installation

### Update System Packages
First, let’s update our system’s package index and upgrade the installed packages to their latest versions:

    $ sudo apt update
    $ sudo apt upgrade -y
Reboot the system after installing updates,

    $ sudo reboot

### Install Required Tools
Next, we need to install some essential tools like curl and wget, which will help us with the installation process:

    $ sudo apt install -y curl wget

### Disable Ubuntu firewall
It is recommended to turn off ufw (uncomplicated firewall):

    ufw disable

###  Install K3s Kubernetes Cluster
We install K3S without traefik, because we will install later on with 
K3s offers several different ways to configure the installation, either with flags or environment variables. The easiest is to append --disable traefik:

    curl -sfL https://get.k3s.io | sh -s - --disable traefik

![K3S Install](./images/K3S_Install.png)

Perfect, above output confirms that script has been executed successfully. Next check the status of K3s using the following command:

    $ sudo systemctl status k3s

If everything is working correctly, you should see a status message indicating that K3s is active and running.

![K3S Status](./images/K3S_Status.png)

### Configure Kubectl
To interact with the K3s Kubernetes cluster, you need to configure the kubectl command-line tool to communicate with the K3s API server. The K3s installation script install kubectl binary automatically for you.

Run the following commands to configure kubectl

    $ mkdir ~/.kube
    $ sudo cp /etc/rancher/k3s/k3s.yaml ~/.kube/config && sudo chown $USER ~/.kube/config
    $ sudo chmod 600 ~/.kube/config && export KUBECONFIG=~/.kube/config

open the file ~/.kube/config and update the server section using the name of your server

![K3S Server](./images/K3S_Server.png)

To ensure everything is set up correctly, let’s verify our cluster’s status:

    $ kubectl get nodes
    $ kubectl cluster-info
    $ kubectl get pods -A

![K3S Info](./images/K3S_Info.png)

### Install Helm
to install Helm execute the following commands:

    curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
    chmod 700 get_helm.sh
    ./get_helm.sh

check the Helm version:

    helm version

if everything looks good you can remove the get_helm.sh

    rm ./get_helm.sh


### Reinstall Traefik Proxy
Traefik can be installed in Kubernetes using the Helm chart from https://github.com/traefik/traefik-helm-chart.

Ensure that the following requirements are met:

- Kubernetes 1.16+
- Helm version 3.9+ is installed

Add Traefik Labs chart repository to Helm:

    helm repo add traefik https://traefik.github.io/charts

You can update the chart repository by running:

    helm repo update

And install it with the Helm command line in a dedicated Namespace:

    kubectl create ns traefik-v2

    helm install --namespace=traefik-v2 -f ./k3s_config/traefik-values.yaml traefik traefik/traefik

and wait for the install to complete.

![Traefik Install](./images/K3S_Traefik.png)


### Exposing the Traefik dashboard

This Helm chart does not expose the Traefik dashboard by default, for security concerns. Thus, there are multiple ways to expose the dashboard. For instance, the dashboard access could be achieved through a port-forward:

    kubectl -n traefik-v2 port-forward deploy/traefik 9000:9000

Another way would be to apply your own configuration, for instance, by defining and applying an IngressRoute CRD:

    kubectl apply -f traefik-dashboard.yaml

below there is an example of IngressRoute

    # traefik-dashboard.yaml
    apiVersion: traefik.io/v1alpha1
    kind: IngressRoute
    metadata:
    name: dashboard
    spec:
    entryPoints:
        - web
    routes:
        - match: Host(`traefik.localhost`) && (PathPrefix(`/dashboard`) || PathPrefix(`/api`))
        kind: Rule
        services:
            - name: api@internal
            kind: TraefikService

### Install cert-manager
According to the docs, the easiest way to install cert-manager is via kubectl apply and pointing to their static manifest (currently 1.14.4).

    kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.14.4/cert-manager.yaml

Verify that cert-manager Pods are running before continuing.

    kubectl get po -n cert-manager

![cert-manager](./images/K3S_cert-manager.png)

#### Create a ClusterIssuer
A ClusterIssuer will issue certificates for any request that comes in from any namespace in the cluster. What follows is a sample ClusterIssuer for the Let's Encrypt staging environment.

    #clusterissuer-letsencrypt.yaml
    apiVersion: cert-manager.io/v1
    kind: ClusterIssuer
    metadata:
    name: letsencrypt-staging
    spec:
    acme:
      # You must replace this email address with your own.
      # Let's Encrypt will use this to contact you about expiring
      # certificates, and issues related to your account.
      email: user@example.com
      server: https://acme-staging-v02.api.letsencrypt.org/directory
      privateKeySecretRef:
      # Secret resource that will be used to store the account's private key.
          name: acme-issuer-account-key
      # Add a single challenge solver, HTTP01 using nginx
      solvers:
      - selector: {}
        # Add http01 challenge for key validation
        http01:
          ingress:
          # Specify the Ingress controller that will use the HTTP01 challenges
            class: traefik

> ##### **NOTE**
> 
> An ingress class is usually only present when there are multiple ingress controllers in a cluster. In the case of a default K3s installation, Traefik Proxy doesn't set an ingress class. It is the default (and only) ingress controller.
> 
> If we used this ClusterIssuer, we would change the solver to not specify any options for the http01 key:
>
>     solvers:
>      - selector: {}
>        # Add http01 challenge for key validation
>        http01:
>          ingress:
>          # Specify the Ingress controller that will use the HTTP01 challenges
>            class: traefik

ClusterIssuer won't work if we're not connected to the public Internet or we are using routable hostnames
We can just create a ClusterIssuer for self-signed certificates.

    # clusterissuer-selfsigned.yaml
    apiVersion: cert-manager.io/v1
    kind: ClusterIssuer
    metadata:
        name: selfsigned
    spec:
        selfSigned: {}


Apply the cluster issuer to your cluster:

    kubectl apply -f clusterissuer-letsencrypt.yaml

![cert-manager-letsencrypt](./images/K3S_cert-manager-letsencrypt.png)

Once deployed, run the command below to retrieve (describe) detailed information about your ClusterIssuer resource (letsencrypt-certificate).

    kubectl describe clusterissuer letsencrypt-staging

If successfully deployed, your ClusterIssuer will have properly applied certificate keys and ACME server Ready, as shown below.

![cert-manager-deployed](./images/K3S_cert-manager-deployed.png)

Now, run the following command to retrieve a list of CRDs related to the cert-manager.

    kubectl get cert-manager

The output below demonstrates that the CRDs for cert-manager have been properly configured and are accessible within your k3s cluster. This configuration is an essential prerequisite for your cert-manager to manage TLS certificates correctly.

![cert-manager-verify](./images/K3S_cert-manager-verify.png)
##### Reusing an ACME Account
You may want to reuse a single ACME account across multiple clusters. This might especially be useful when using EAB. If the disableAccountKeyGeneration field is set, cert-manager will not create a new ACME account and use the existing key specified in privateKeySecretRef. Note that the Issuer/ClusterIssuer will not be ready and will continue to retry until the Secret is provided.


    apiVersion: cert-manager.io/v1
    kind: ClusterIssuer
    metadata:
    name: my-acme-server-with-existing-acme-account
    spec:
    acme:
        email: user@example.com
        disableAccountKeyGeneration: true
        privateKeySecretRef:
        name: example-issuer-account-key


##### Generate a Certificate For the Dashboard

It's possible with cert-manager to have certificates generated automatically through annotations on the Ingress resource, instead of creating them automatically, we'll declare them with a Certificate resource to have control over the resources our cluster generates

    # dashboard-certificate.yaml
    apiVersion: cert-manager.io/v1
    kind: Certificate
    metadata:
      name: dashboard
    spec:
      dnsNames:
      - "traefik.cn-srv-vt-k3s01.home.arpa"
      issuerRef:
        kind: ClusterIssuer
        name: letsencrypt-staging
      secretName: dashboard-crt

Copy and save that as dashboard-certificate.yaml. Edit it to change the hostname to use your own IP address, and apply it to the cluster.

    kubectl apply -f dashboard-certificate.yaml

![dashboard-certificate](./images/K3S_cert-manager_dashboard-certificate.png)


**Add the Certificate to the IngressRoute**

To use this certificate, we need to make two changes to our IngressRoute:
Change the entrypoint from web to websecure
Add a tls key that points to the Secret where our certificate is stored.

this is the new IngressRoute for the dashboard using the certificate created previously.

    # traefik-dashboard.yaml
    apiVersion: traefik.io/v1alpha1
    kind: IngressRoute
    metadata:
      name: dashboard
    spec:
      entryPoints:
        - websecure
      tls:
        secretName: dashboard-crt
      routes:
        - kind: Rule
          match: Host("traefik.cn-srv-vt-k3s01.home.arpa")
          services:
            - name: api@internal
              kind: TraefikService
        - kind: Rule
          match: Host("traefik.cn-srv-vt-k3s01.home.arpa") &&  PathPrefix("/api")
          services:
            - name: api@internal
              kind: TraefikService

Apply the new ingress route

    kubectl apply -f ./k3s_config/traefik-dashboard.yaml

Now if you visit the dashboard, you'll be greeted by a certificate warning, and after accepting that terrible risk, you'll be taken to the secured dashboard.

**Add a Redirect for HTTP**
This is all good, but now we don't have anything listening on HTTP. Let's create a new IngressRoute and Middleware to bounce HTTP to HTTPS.

The redirectScheme middleware will redirect http:// to https://. We're adding permanent: true because we want this redirect to be permanently stored in the browser.

    # middleware-redirectScheme.yaml
    apiVersion: traefik.containo.us/v1alpha1
    kind: Middleware
    metadata:
      name: redirect-permanent
    spec:
      redirectScheme:
        permanent: true
        scheme: https

Copy and save that as middleware-redirectScheme.yaml and then apply it to your cluster.

    kubectl apply -f middleware-redirectScheme.yaml

Create a new IngressRoute for HTTP that will listen on the web entrypoint and will use the redirect-permanent Middleware.

    # traefik-dashboard-http.yaml
    apiVersion: traefik.containo.us/v1alpha1
    kind: IngressRoute
    metadata:
      name: traefik-dashboard-http
    spec:
      entryPoints:
      - web
      routes:
      - kind: Rule
        match: Host("traefik.cn-srv-vt-k3s01.home.arpa")
        services:
        - name: api@internal
          kind: TraefikService
        middlewares:
        - name: redirect-permanent

Copy and save that as traefik-dashboard-http.yaml. Edit the hostname to reflect your local cluster's address, and then apply it to the cluster.

    kubectl apply -f traefik-dashboard-http.yaml

Now when you visit the dashboard over HTTP you'll be redirected to HTTPS:

    curl -si http://traefik.cn-srv-vt-k3s01.home.arpa | head -n 1

    HTTP/1.1 301 Moved Permanently