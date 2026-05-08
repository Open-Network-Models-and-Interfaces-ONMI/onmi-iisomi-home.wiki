# Participants
  * Bernd Zeuner
  * Jonathan Sadler
  * Kam Lam
  * Scott Mansfield
  * Italo Busi

# Agenda

* Administrative
  * Call plan (schedule, moderator)
* Discussion Topics
  * UML model related terminology: [issue #317](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/317)
  * Fill out OpenModelStatements in the Data Dictionary: [issue #314](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/314)
  * Extending description and references: [issue #315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
  * Cross referencing multiple versions of the same model: [issue #312](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/312)
  * Papyrus 7.1.0 (2025-06) Recommendations: [issue #318](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/318)
* Plan the next steps of the deliverable publications
* AOB

# Discussion

## UML model related terminology

The DD is one-to-one association between an UML module and a Data Dictionary

The title of a DD could be formatted as \<\<short-module-name>> + "Data Dictionary"

For example, the itut-otn UML module can be called ITU-T G.875 OTN module and the corresponding Data Dictionary title can be "ITU-T G.875 OTN Data Dictionary"

Note: no need to add a prefix "Base" when the module name corresponds with the model name. For example, the OTN model contains the OTN module (itut-otn), the fgOTN module (itut-fgotn), the CRB module (itut-cbr) and the OTN legacy module (itut-otn-legacy)

Next steps:
- check whether this issue is ITU-T Q14/15 specific or there is a need to update the UML guidelines to clarify the terminology

## Fill out OpenModelStatements in the Data Dictionary

It is suggested to keep the contact and revision statements in the OMS empty and put all the information in the UML comment, in order to avoid duplicated information which can be inconsistent.

Next steps:
- check if the issue is resolved with the latest versions of Papyrus and GenDoc

## Extending description and references

Next steps:
- update the UML and GenDoc guidelines

# Next Meetings
  * 15 May 2026 lead by ?

