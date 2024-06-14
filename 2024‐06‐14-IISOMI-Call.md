# Participants
* Prathiba Jeevan
* Andrea Mazzini
* Kam Lam
* Italo Busi
* Bernd Zeuner

# Discussions
## UML-YANG mapping tool
* Prathiba presented the 5G-xHaul repository structure and how the various versions of the UML-YANG mapping tool could be stored in Github:
![2024-06-14 15_26_56-IISOMI](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-home/assets/6310277/0783483d-6f7c-4064-bd93-6ed43e6b5613)
* Andrea: Unfortunately we don't have a common version of the UML-YANG mapping tool
* Italo: Use different repositories for the different mapping tools (names need to be decided)
  * xHaul
  * TAPI
  * ITU-T
  * Generic: [onmi-iisomi-uml-yang](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-yang)
## YANG-Swagger mapping tool
* [YangJsonTools](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/tree/ToolChain/YangJsonTools)
* [Binary CLI 1.1.14](https://github.com/bartoszm/yang2swagger/releases/tag/1.1.14)
* It is used, but it creates Version 2.0 Swagger specifications
* Can be transformed to OpenAPI (version 3.0.0): [Swagger Editor](https://editor-next.swagger.io)
## Tool User Guidelines
* [UML2Yang Tool User Guide.docx](https://github.com/Open-Network-Models-and-Interfaces-ONMI/TAPI-Documentation/blob/main/ToolingGuidelines/UML2Yang%20Tool%20User%20Guide.docx) describes how to create - from UML - YANG and then Swagger from this YANG
