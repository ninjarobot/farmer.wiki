AGIC Resources
==============

To implement:

* Azure Container Registry: Diagnostics settings 
* AKS Agent Pool: additional settings
    - scale sets
    - autoscaling
    - availability zones
    - node labels
    - node taints
* AKS Addon Profiles: new complex property
    - httpApplicationRouting
    - omsagent
    - aciConnectorLinux
    - azurepolicy
    - kubeDashboard
    - ingressApplicationGateway
* AKS Azure AD Profile: new complex property
* AKS Autoscaler Profile: new complex property
* AKS API Server Access Profile: new complex property
* AKS Diagnostics settings
* OMS Solution
    - ARM resource: Microsoft.OperationsManagement/solutions
    - Solution: OMSGallery/ContainerInsights
* Private DNS Zones
    - Vnet links
    - Private DNS Zone Groups
* Private endpoints
    - Private link to DNS
    - Private link to ACR
    - Private link to key vault
* App Gateway
    - Zones
    - *Skus
    - *IP config
    - *Frontend IP config
    - *SSL certificates
    - *Frontend ports
    - Autoscale
    - *Probes
    - *Backend address pools
    - *Backend HTTP settings
    - *Http listeners
    - *Request routing rules
    - Web application firewall configuration
    - Diagnostics settings

Project
=======

* Application Gateway - ARM resource (Eugene)
* Application Gateway - builder DSL (Weronika)
* AKS ingress application gateway ARM resource change (new profile + JSON model)
* AKS ingress application gateway builder (DSL)
