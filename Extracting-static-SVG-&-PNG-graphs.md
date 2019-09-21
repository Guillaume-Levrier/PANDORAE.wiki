## Users
PANDORÆ allows you to extract SVG and PNG graphs from any type. When you start a TYPE, a third button (below the `MENU` and the `CONSOLE` buttons) appears. This `EXPORT` button toggles the main menu, except it now shows the EXPORT option, which allows for three options:
* `SVG`: exports a [SVG](https://en.wikipedia.org/wiki/Scalable_Vector_Graphics) graph of the current view _without the tooltip_.
* `PNG`: exports a PNG image of the current view, _with the tooltip included_.
* `DESCRIPTION`: exports a PNG image of the current tooltip.

Using the screenshot tool bundled with your operating system will have a similar result as PNG and DESCRIPTION. All graphs are saved in the `Pictures` or `Images` folder of the current user. Please be aware that the graphs are named based on the dataset name. **If you don't rename the graph you just extracted, the next one taken from the same dataset will overwrite the previous graph**. 

## Developers
This screenshot exporter uses electron's native [capturePage()](https://electronjs.org/docs/api/browser-window#wincapturepagerect-callback) function and Mike Bostock's [saving SVG](https://observablehq.com/@mbostock/saving-svg) function.