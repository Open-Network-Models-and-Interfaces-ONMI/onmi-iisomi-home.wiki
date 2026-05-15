# Participants
  * Jonathan Sadler
  * Kam Lam
  * Scott Mansfield
  * Bernd Zeuner

# Agenda
  * Fill out OpenModelStatements in the Data Dictionary: [#314](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/314)
    * Action items
    * Address questions from Italo
  * Extending description and references: [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
    * Clarify if the provided Gendoc script does address the agreed documentation in [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
  * UML model related terminology: [#317](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/317)
    * Discuss section 7.2.2 Model Structure of the [UmlModellingGuidelines](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/tree/develop/UmlModellingGuidelines)

# Discussions
  * OpenModelStatement
    * Models which are only published in Papyrus define the information in the OpenModelStatement Stereotype as is?
    * Models whose DD is published using Gendoc:
      * The OpenModelStatement properties **contact** and **revision** are defined in (one/two different?) _Applied comments_?
      * The defined _contact_ and _revision_ properties who do not have a value (shall be omitted/are just listed with their names?)?
      * The default values defined for _contact_ and _revision_ in the OpenModelStatement Stereotype shell be deleted in the Papyrus model?
  * Extending description and references
    * The note should be printed differently depending on whether the attribute has comments and/or reference stereotype?
    * The names of the redefined attribute and its containing object class should be written in the NOTE?<br>
      Example: NOTE: This attribute updates the description and the reference of the fooInt attribute of the FooBase object class.?
  * UML model related terminology
    * The term **Papyrus Module** is (not?) ITU-T Q14/15 specific?
    * The term **Papyrus Module** should be added to section _7.2.2 Model Structure_ of the UmlModellingGuidelines?

# Next Meetings
  * 29 May 2026 lead by Scott
  * 5 June 2026 lead by Kam
