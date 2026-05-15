# Participants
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
    * Models which do not use Gendoc store the information in the OpenModelStatement Stereotype as is
    * Models whose use Gendoc in order to extract the necessary information:
      * The OpenModelStatement properties **contact** and **revision** are defined in two different mandatory _Applied comments_
      * The defined **optional** properties of _contact_ and _revision_ who do not have a value shall be omitted
    * Regarding _Is it possible to format the "- description: " to align long description on a tab right after "- description:"_
      * Bernd presented an initial workaround for the Gendoc script which has some limitations
      * Scott proposed to convert this information into a table.
      * Action item Bernd: Draft a Gendoc script for such a table.

# Next Meetings
  * 29 May 2026 lead by Scott
  * 5 June 2026 lead by Kam
