# Azure networking topologies 

Below are the two main reference patterns for DC connectivity in Azure.

* The "hybrid cloud" pattern to privately connect your datacenters to Azure via a VNP tunnel or an Azure ExpressRoute circuit
* The "hub-and-spoke" pattern to connect privately hundreds of VNET in the cloud to your datacenter via central connectivity hubs

## Use-case #1 - Azure VNET to VNET peering

![](https://media-exp1.licdn.com/dms/image/C4E12AQHTjE7AnFku8g/article-inline_image-shrink_1500_2232/0/1565115499283?e=1615420800&v=beta&t=HWjWSCK4gUk7hugExcaZEUajhRs92dIetc1pxZTllpo)

## Use-case #2 - Azure VNET to on-prem via transit VPN / ER GW

![](https://media-exp1.licdn.com/dms/image/C4D12AQHaVroPXkxQRw/article-inline_image-shrink_1500_2232/0/1581876472809?e=1615420800&v=beta&t=NRROwuFkBuG6UXD90PVDrpV9MQhxBd_ijv6eD4FeJtw)

## Use-case #3 - Azure spoke to spoke VNET via a Network Virtual Appliance

![](https://media-exp1.licdn.com/dms/image/C4E12AQG3XPW7VVPjWA/article-inline_image-shrink_1500_2232/0/1565115584522?e=1615420800&v=beta&t=CWuaJ_L5EjVt2_p0MIQCn4qmRQ1nGGUoy1I19B3pQIs)

## Use-case #4a - Azure spoke to spoke via multi-hop transit over VNET peerings (cross geos)

![](https://media-exp1.licdn.com/dms/image/C4E12AQFLKYnufa07aw/article-inline_image-shrink_1500_2232/0/1565115650304?e=1615420800&v=beta&t=SLlx97GUJfrW57VoHA_iXJfeO45WF5ZF6Xj6d5NBzYw)

## Use-case #4b - Azure spoke to spoke via multi-hop transit over a site-to-site VPN (cross geos)

![](https://media-exp1.licdn.com/dms/image/C4E12AQHHayWae07l7Q/article-inline_image-shrink_1500_2232/0/1565115681152?e=1615420800&v=beta&t=QuI51l-IdNhwfnec-snSjWYaoHxROSLfA7DCclGYu5w)

## Use-case #4c - Azure spoke to spoke via multi-hop transit over an Azure ExpressRoute Premium circuit (cross geos)

![](https://media-exp1.licdn.com/dms/image/C4E12AQFJFHJlbpuiFA/article-inline_image-shrink_1500_2232/0/1565115710177?e=1615420800&v=beta&t=BZQqDu2YmPbASGvWoep7NMtYijUYH-OBE0CHNPJSygg)

## Use-case #5 - On-prem DC to on-prem DC via ER global reach (cross geos)

![](https://media-exp1.licdn.com/dms/image/C4E12AQGHZUNjh2OGGA/article-inline_image-shrink_1000_1488/0/1565115740492?e=1615420800&v=beta&t=RG-A7e1xSJ83my2E3wl_8hJDLe50ODrwm2lX0rZ2zo8)