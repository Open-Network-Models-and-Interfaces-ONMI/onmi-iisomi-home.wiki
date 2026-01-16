# Participants
  * Bernd Zeuner
  * Scott Mansfield
  * Italo Busi
  * Kam Lam

# Agenda
  * Papyrus 7.1
  * See [2025‐12‐19 IISOMI Call minutes](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-home/wiki/2025%E2%80%9012%E2%80%9019-IISOMI-Call) 
  * See [2026‐01‐09 IISOMI Call minutes](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-home/wiki/2026%E2%80%9001%E2%80%9009-IISOMI-Call) 

# Discussion
  * Create a new model into 2025.06/7.1.0, make some updates to the model, export the updated model and import it into 2020.06/4.16
    * Small model created using 2025.06/7.1.0, imported that into 2020.06 and the figure from 2025.06 was missing.
      * Diagrams created XWT (GMF-old way) appears in the 2020.06/4.16 environment. The CSS was there, but needed to be reapplied globally.
      * EEF (Sirius-new way) and when imported into 2020.06 no diagrams appeared.
      * The EEF diagrams were not in the model explorer.
  * Open a 2025.06/7.1.0 workspace using 2020.06/4.16
    * Warning message that the workspace that was opened gives a warning message (controlled by .metadata directory)
    * Delete .metadata directory.  Then started 2020.06/4.16 and a new .metadata directory was created.
    * Imported into the workspace using 2020.06/4.16 the model created using 2025.06/7.1.0.  Model explorer shows all classes, but the EEF diagrams were missing, and opening a XWT diagram, the diagram was empty.

* 2025.06/7.1.0 create a new XWT diagram, that works in 2020.06/4.16.  The diagrams exists and shows the content of the diagram.   CSS styles need to be reapplied in the 2020.06/4.16 environment.

* Recommendation:  For the meantime, three options
   * Update the models in both environments. When using the new environment, only create "old-style (not Sirius) class diagrams.
   * Alternatively, use the new environment and watch for errors, reverting back if necessary.
   * Continue to use the old environment.
* **Recommendation: If using the new environment, don't create Sirius diagrams.**

* Next test is to test GenDoc with new environment and Sirius Diagrams.

# Meetings
  * 23 Jan is the next meeting [meeting list](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-home/wiki/IISOMI-Meetings-Calendar#meetings)