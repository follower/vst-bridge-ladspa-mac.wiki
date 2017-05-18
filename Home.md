## vst-bridge-ladspa-mac Wiki


### Historical mailing list posts about VST Enabler/Bridge

 * September 2003 [[Audacity-devel] LADSPA/VST bridge ](https://sourceforge.net/p/audacity/mailman/message/12718143/) (VST Enabler a.k.a. `ladspa-vst-bridge-0.1.0`)

 * November 2006 [[Audacity-help] VST-Bridge regression on OS X PPC](https://sourceforge.net/p/audacity/mailman/message/17907964/) (VST Bridge):
   > I redid the code since it had a couple of bugs, add a new VST control type,
   > and wanted to "clean" it up a bit.  I called it Bridge as it was a complete
   > rewrite and I wanted to make sure that folks understood that, even though it
   > does the same thing, it would be different.
   > 
   > [...]
   > 
   > The paths where the new Bridge and Enabler look for VST plugins first in the
   > path defined by the VST_PATH environment variable and then:
   > 
   > ~/Library/Audio/Plug-Ins/VST  
   > /Library/Audio/Plug-Ins/VST
   >
   > [...]
   > 
   > One thing that you may be running up against is that the Bridge will NOT
   > load older CFM (or Mac OS 9) plugins such as Freeverb (the one that I found
   > anyway) and all of the mda* plugs-ins. [Note: this applies to v1.0]
