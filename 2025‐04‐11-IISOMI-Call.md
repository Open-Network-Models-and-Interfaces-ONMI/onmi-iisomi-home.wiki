# Participants
  * Jonathan Sadler
  * Italo Busi
  * Scott Mansfield
  * Kam Lam
  * Xiang Yun

# Discussions
  * Issue: [#312](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/312)
    * Resolution agreed: it would be good to document this new guideline in the Papyrus guidelines together with the rationale.
  * Issue: [#314](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/314)
    * Given the way the stereotypes are defined, it is possible to print in GenDoc all the OMS stereotypes with the exception of the revision stereotypes, which is what we actually need.
      - [ ] Scott, Bernd and Nigel to continue investigating how to resolve this issue with GenDoc
    * Two possible work-arounds to use until the solution is defined:
      1. Copy the information from the revision OMS statements into a single UML comment associated with the model
      2. Copy the information from the revision OMS statements into the description associated with the OMS
    * Option 1 is preferred
      - [ ] Scott to update the GenDoc templates accordingly
  * Issue: [#313](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/313)
    * It is not clear why the setting should be that the scaling is performed by the System but the approach seems working