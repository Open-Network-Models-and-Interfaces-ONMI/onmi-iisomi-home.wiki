# Participants
  * Italo Busi
  * Kam Lam
  * Scott Mansfield

# Agenda
  * Papyrus 7.1

# Discussion
  * [YouTube Video with Sirius Migration Info](https://www.youtube.com/watch?v=eUud1iHM34g)
    * (editorial comment) not much useful information, but it does provide an overview
  * Papyrus Release 7.1.0 tests
    * Check that the latest version of Papyrus and Gendoc can work with existing models in the meeting on December 19, 2025
       * Existing models work, the diagrams work, gendoc works
       * But....   This is using the old rendering system, not the Sirius-based system that is new for the diagrams.
          * [Issue #19](https://gitlab.eclipse.org/eclipse/papyrus/discussion/-/issues/19)
	   * Further testing indicates a few scenarios:
	      * If you have an old model, the CSS that was attached is still active (new classes look as expected, based on the CSS)
          * If you have an old model and want to change or update a CSS attached you need to change to the XWT renderer (Window->Preferences->Papyrus->Properties UI->XWT)
		  * If you have a new model and want to use CSS, set XWT in the Properties UI (same as above)
		     * Even if you switch back to EEF, the diagrams will follow the CSS.
    * An already existing UML model can be imported to 7.1.0 and Gendoc is able to create the DD
          * For existing models this has been tested and does work using Gendoc 7.2.0 (20
    * 7.1.0 models have now 4 files: in addition to .di, .notation and .uml it contains also an .aird file containing the sirius diagrams
	   * Not sure what the .aird file is, but it gets automatically generated when you import an old model into 7.1.
	   
# Meetings
  * Next two weeks (26 Dec and 2 Jan) are cancelled
  * 9 Jan is the next meeting [meeting list](https://github.com/Open-Network-Models-and-Interfaces-ONMI/onmi-iisomi-home/wiki/IISOMI-Meetings-Calendar#meetings)