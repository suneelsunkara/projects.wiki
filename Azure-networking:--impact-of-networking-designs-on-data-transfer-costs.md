# Azure networking topologies 

Below are the two main reference patterns for DC connectivity in Azure.

* The "hybrid cloud" pattern to privately connect your datacenters to Azure via a VNP tunnel or an Azure ExpressRoute circuit
* The "hub-and-spoke" pattern to connect privately hundreds of VNET in the cloud to your datacenter via central connectivity hubs

## Use-case #1 - Azure VNET to VNET peering

![](https://media-exp1.licdn.com/dms/image/C4E12AQHTjE7AnFku8g/article-inline_image-shrink_1500_2232/0/1565115499283?e=1615420800&v=beta&t=HWjWSCK4gUk7hugExcaZEUajhRs92dIetc1pxZTllpo)

Use-case #2 - Azure VNET to on-prem via transit VPN / ER GW
Use-case #3 - Azure spoke to spoke VNET via a Network Virtual Appliance
Use-case #4a - Azure spoke to spoke via multi-hop transit over VNET peerings (cross geos)
Use-case #4b - Azure spoke to spoke via multi-hop transit over a site-to-site VPN (cross geos)
Use-case #4c - Azure spoke to spoke via multi-hop transit over an Azure ExpressRoute Premium circuit (cross geos)
Use-case #5 - On-prem DC to on-prem DC via ER global reach (cross geos)
