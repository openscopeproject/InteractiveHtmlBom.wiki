# Interactive HTML BOM plugin for KiCad

This plugin was born from necessity of generating convenient BOM listing with ability to easily search for components and their placements on the pcb.

This is really useful when hand soldering your prototype and you have to find the 50 places where that 0.1uF cap should be or which of these SOP8 footprints are for the same micro. Dynamically highlighting all components in the same group on the rendering of the pcb makes manually populating the board so much easier.

This plugin utilizes Pcbnew python bindings to read pcb data and render silkscreen, footprint pads, text and drawings. Additionally it can pull data from schematic if you export it through netlist file or through xml file that Eeschema can generate from it's internal bom tool. That extra data can be added as additional columns in the BOM table (for example manufacturer id) or it can be used to indicate which components should be omitted altogether (dnp field). For full description of functionality see usage page.

Generated html page is fully self contained, doesn't need internet connection to work and can be packaged with documentation of your project or hosted anywhere on the web. 

[See demos](https://openscopeproject.org/InteractiveHtmlBomDemo/) to get better idea of capabilities of this plugin.

Wiki overview:
* [Installation page](Installation) explains how to install the plugin.
* [Usage page](Usage) explains how to use it.
* [Compatibility page](Compatibility) lists supported ECAD software and has some information on adding support for new formats.
* [Customization page](Customization) has information about developing custom style and functionality.
* [Tips and Tricks](Tips-and-Tricks) contains random useful tidbits of information.
* [FAQ page](FAQ) is useful to glance over before you report an issue or ask a question.
