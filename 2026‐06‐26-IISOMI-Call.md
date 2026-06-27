# Participants
  * Italo Busi
  * Bernd Zeuner

# Agenda
  * Fill out OpenModelStatements in the Data Dictionary: [#314](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/314)
    * Word Macro from Italo
    * Update from Scott on the solution that solve the issue inside the Gendoc script
  * Extending description and references: [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
    * Clarify if the provided Gendoc script does address the agreed documentation in [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
  * UML model related terminology: [#317](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/317)
    * Discuss section 7.2.2 Model Structure of the [UmlModellingGuidelines](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/tree/develop/UmlModellingGuidelines)

# Discussions
  * OpenModelStatement
    * The Word Macro from Italo in #314 does not create a pretty formatted table when a "non-English" Word application is used. In addition, Visual Basic is notifying a "run time error".<br>
      The analysis showed that some code in Visual Basic are automatically translated into the "non-English" language which might cause the problems.
    * There was an email exchange **after the meeting** on Scott's updated proposal to read the content of the OpenModelStatement directly with Gendoc.<br>
      The proposal is using eObject and eGet to retrieve the _revision_ property and looked very promising. But it did not work with some UML models. Scott found out that the default values defined for the OpenModel Statement properties causes the problems. They are surrounded by "<" and ">" characters. These characters are also used in Gendoc to control the script.<br>
      Removing these characters solved the issue.<br>
      An updated Gendoc script that reads the whole OpenModelStatement content was drafted and added to #314. It will be discussed next meeting.      

# Next Meetings
  * 17 July 2026 lead by Bernd
  * 31 July 2026 lead by Italo