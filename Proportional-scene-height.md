The question often arizes how to set the height of a Hype document in a proportional manner. This might become necessary when embeding the document in a responsive setting or when wanting to animate the scene height.

## Setting scene height in Hype

Setting the scene height in Hype allows you to chose either a fixed height in pixel or to enable a flexible height based on percentage. This is done by switching the Hype document from a pixelbased height to a percentage based height on the CSS level (class `HYPE_document`). Meaning it introduces a dependency on the surrounding HTML element to set the height as it only will occupy a percentage of the height. In the regular Hype preview this isn't a problem as the Hype document is place right on the page making the HTML body tag the surrounding HTML element. Therefor, a percentage based height will be calculated based on the the browser window dimensions. If you use the HTML genrated by Hype directly this is mostly a sufficent solution.

## Why does a percentage based height disappear?

In most cases a Hype document using percentage based dimensions creates problems when embed in a surrounding HTML element that doesn't have any height properties. To make things clear, the problem could also arise with a percentage based width although in most cases the width is determined by the document/page wrapper as it plays an essential role in determing responsive layout breakpoints across our current Internet serving multiple device sizes. The solution is to set the height of the surrounding HTML element





 Given that Hype positions element in an absolute manner, enabling a flexible height gives you additional space 