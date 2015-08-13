[[_TOC_]]

# <a name="condbreak_top" id="condbreak_top">Feature Showcase: Using Conditional Breakpoints</a>

Conditional breakpoints are used to pause the debugger when specific events occur, such as when a variable equals a certain value, an exception occurs, or a function completes execution. This showcase uses a variable in the Perl sample program; on the Projects menu, select **Sample Project**, then double-click _perl_sample.pl_ in the Project Manager.

[[../img/tourlet_condbreak_dial.gif]]Invoke the Breakpoint Properties dialog box (**Debug|Add\Edit Breakpoint**).  
[[../img/tourlet_arrow.gif]]  

[[../img/tourlet_condbreak_config.gif]]On the **Conditional** tab, configure a breakpoint as shown. The break will occur on line 50 when the `$sum` variable is equal to $11.75.  
[[../img/tourlet_arrow.gif]]  

[[../img/tourlet_condbreak_tab.gif]]The breakpoint is displayed on the margin of the program file, and on the **Breakpoints** tab.  
[[../img/tourlet_arrow.gif]]  

[[../img/tourlet_condbreak_debug.gif]]Run the debugger. Execution pauses on line 50, when the `$sum` variable is equal to $11.75.