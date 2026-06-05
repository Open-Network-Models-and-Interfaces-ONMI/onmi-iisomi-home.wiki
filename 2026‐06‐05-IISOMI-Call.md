# Participants
  * Scott Mansfield
  * Jonathan Sadler
  * Italo Busi
  * Bernd Zeuner
  * Kam Lam

# Agenda
  * Action Item Review
  * Extending description and references: [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
    * Clarify if the provided Gendoc script does address the agreed documentation in [#315](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/315)
  * UML model related terminology: [#317](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/317)
    * Discuss section 7.2.2 Model Structure of the [UmlModellingGuidelines](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/tree/develop/UmlModellingGuidelines)
  * AoB
  * Next Meetings

# Discussions
  * Action Item Bernd in [#314](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-uml-common/issues/314): Draft a Gendoc script
    * Gendoc script and output document; with and without using a table structure was provided by Bernd<br>
      The Gendoc script using the table structure was agreed.
    * ITU-T uses a different structure for the _revision_ property (only version, date, reference and description are used and displayed in a table; without the names of the properties):<br><br>
      <img width="730" height="118" alt="2026-06-05 16_54_31-itut-sync-DD docx  -  Schreibgeschützt - Word" src="https://github.com/user-attachments/assets/7735fb17-3765-4d72-8949-35a80bfdbbfa" /><br><br>
      This table is currently created manually.<br>
      There was a question if such a table could be created automatically and how do we have to structure this text in Papyrus to enable this.<br><br>
      **Agreement:** Since this table is not in line with the structure defined in the IISOMI _OpenModelStatement_ stereotype definition, it is **not** added to the IISOMI guidelines.

    * An additional issue was found based on the ITU-T table above:<br>
      The _revision.description_ property could contain quite a long text which may not fit into a single line; i.e., if text needs to wrap to the next line, it is not indented at the beginning of that line. While it is possible to insert a line feed into the Papyrus _comment_, it is difficult to predict exactly where it will appear.<br>
      This is also an issue for the IISOMI guidelines and needs further investigation.
  * Other agenda items were not discussed.

# Next Meetings
  * 12 June 2026 lead by Italo