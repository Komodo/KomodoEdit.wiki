[[_TOC_]]

# <a name="debug_xslt_top" id="debug_xslt_top">Feature Showcase: Debug an XSLT Program</a> (Komodo IDE only)
When [debugging XSLT](../debugxslt#debugxslt_top) programs in Komodo, view the execution location of the XSLT file and the XML input file at the same time.

Before you start: Open the _xslt_sample.xsl_ file contained in the [sample project](../getstarted#Opening_the_Sample_Project). The key bindings used in this showcase are for Windows/Linux users. To find the equivalent key bindings for OS X, click **Help|Key Bindings**.

[[../img/tourlet_debug_xslt_step.gif]]On the **Debug** menu, click **Step In**.  
[[../img/tourlet_arrow.gif]]  

[[../img/tourlet_debug_xslt_birds.gif]]In the Debugging Options dialog box, enter _birds.xml_ (also in the Komodo Sample Project) as the input file. Click **OK**.  
[[../img/tourlet_arrow.gif]]  

[[../img/tourlet_debug_xslt_split.gif]]Komodo displays split editor pane with yellow arrows showing point of execution in both the XML and XSLT files. Step through the code using the **Step In** button ('F11'), or [set breakpoints](../debugger#toggle_breakpoint) and use the **Go/Continue** button ('F5').  
[[../img/tourlet_arrow.gif]]  

[[../img/tourlet_debug_xslt_htmlout.gif]]When debugging is complete the results of the transformation appear in the [Output](../workspace#Output_Pane) tab. Select the **HTML** tab to preview the rendered results.