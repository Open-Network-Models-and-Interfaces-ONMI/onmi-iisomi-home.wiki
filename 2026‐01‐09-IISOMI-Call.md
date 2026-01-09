# Participants
  * Bernd Zeuner
  * Scott Mansfield
  * Italo Busi
  * Kam Lam

# Agenda
  * Papyrus 7.1

# Discussion
  * Download site for Papurus Release 7.1.0 (2025.06) : [Papurus Release 7.1.0](https://download.eclipse.org/justj/?file=modeling/mdt/papyrus/papyrus-desktop/rcp/2025-06/7.1.0)
    * In the Configuration setting file papyrus-desktop, s/Xms256m/Xms4096/, s/Xmx1024m/Xmx8192m/ 
  * Papyrus Release 7.1.0 tests that have been done:
    * See [2025‐12‐19 IISOMI Call minutes](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-home/wiki/2025%E2%80%9012%E2%80%9019-IISOMI-Call) 
       * Existing models work, the diagrams work, gendoc works
       * For Sirius-based rendering system for diagrams, See [Eclipse/Papyrus/Discussion/Issue #19](https://gitlab.eclipse.org/eclipse/papyrus/discussion/-/issues/19)
	   * Further testing indicates a few scenarios:
	      * If you have an old model, the CSS that was attached is still active (new classes look as expected, based on the CSS)
          * If you have an old model and want to change or update a CSS attached you need to change to the XWT renderer (Window->Preferences->Papyrus->Properties UI->XWT)
		  * If you have a new model and want to use CSS, set XWT in the Properties UI (same as above)
		     * Even if you switch back to EEF, the diagrams will follow the CSS.
          * An already existing UML model can be imported to 7.1.0 and Gendoc is able to create the DD
             * For existing models this has been tested and does work using Gendoc 7.2.0 (20
          * 7.1.0 models have now 4 files: in addition to .di, .notation and .uml it contains also an .aird file containing the sirius diagrams
    * F4 doesn't work for Sirius Diagram
    * Continue to use the old diagram, not to use the Sirius diagram
    * Test to be done: 
       * Import an old model into 7.1.0 (2025.06), make some updates to the model, export the updated model and import it into 4.16 (2020.06)
	   
# Meetings
  * 16 Jan is the next meeting [meeting list](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-home/wiki/IISOMI-Meetings-Calendar#meetings)