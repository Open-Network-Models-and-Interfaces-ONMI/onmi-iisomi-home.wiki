# Participants
  * Italo Busi
  * Bernd Zeuner

# Discussions
  * New Papyrus Release 7.1.0 is available; for details see: [Overview of Papyrus Releases](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/wiki/Overview-of-Papyrus-Releases)
    * It seems that the workaround defined in Issue [#313](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/313) is no longer nesessary
    * It was possible to install Gendoc 0.7.2.202503260430
    * The diagrams imported from 2020-06 version look OK
    * Further testing is still required
  * Relationship between the support stereotype and the multiplicity
    * Section 5.10 (Qualifiers and Conditions) in the [UML Modelling Guidelines](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/blob/develop/UmlModellingGuidelines/Draft_TR-514_UML_Modeling_Guidelines_v1.3.04.docx) defines these relationships in a table<br>
This table needs to be enhanced to cover also the guidelines for the existence of the attribute.
  * Association member ends
    * The member ends of an association become attributes in UML. Having therefore the same properties as attributes.
    * This is also true for the _writeAllowed_ property having CREATE_AND_UPDATE as its default value. We need further discussion if this is applicable.
