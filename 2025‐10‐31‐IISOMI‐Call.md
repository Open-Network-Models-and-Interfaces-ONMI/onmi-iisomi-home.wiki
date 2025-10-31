# Participants
  * Bernd Zeuner
  * Jonathan Sadler
  * Italo Busi

# Planned discussions
  * Specify target stereotype
    * Added in UML mainly to support automatic translation from UML to YANG. Not really needed for pure UML definitions.
    * Discussed the possibility to deprecate it
      * No more used by pure UML definitions
      * Can still be used in case the UML2YANG translation tool is used
    * Since, de facto, the UML2YANG translation tool is either not used at all or just used for the first round of creation of YANG model, followed by manual maintenance, it might be worthwhile reconsidering:
      * the whole process of pruning&refactoring UML and automatic translation from UML2YANG
      * the need to maintain the UML2YANG mapping guidelines
  * G.875 UML model to check with IISOMI: see github issue [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
  * GitHub issues: 
    * [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315) Extending description and references
