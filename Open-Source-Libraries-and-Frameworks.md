# **Open Source Libraries for Open Sketch:**

Open Source Drawing Library Candidates:JGraph/mxGraph is free graphing library that allows client-side creating of diagrams and graphs (more like mindmaps or concept maps than linear graphs). It also features support for creating images of the graphs that was created by the library.

## Architecture of mxGraph

- It features a basic coordinate based system used by other javascript libraries that render 2D shapes, probably built on HTML5 Canvas api.

- Top class is mxGraph, which encapsulates the Graph canvas, all other objects such as style objects, graphModel objects (which represent the drawable shapes), etc. are attached to this main object.

- Another useful feature of this library is its use of CSS for styling the elements, which gives us greater flexability and we can seperate most of the UI components from the Canvas, so we do not have to render things like buttons and toolboxes inside HTML canvas. Instead we can use normal HTML tag elements.

- It also has support for files, where we can save the graph Canvas to local machine.

- Interestingly it also has features for exporting file as XML, which can be used for transfering the graph rendering of canvas to the server. We can then send the entire XML to another client machine.

source: https://jgraph.github.io/mxgraph/docs/tutorial.html

Some Code snippets on how we can save Canvas objects to Server using JSON

![CanvasObjectExample](https://github.com/ragu-S/OpenSketch/blob/master/miscellaneous/javascript-canvasObject.png)

then simply use JSON.stringfy(canvas);

to get:

![MongoDb representation of CanvasObject](https://github.com/ragu-S/OpenSketch/blob/master/miscellaneous/javascript-mongoDb-CanvasObject.png)

source: http://stackoverflow.com/questions/9478659/how-to-send-html-canvas-data-to-server

Its a lot of objects especially since we have to manage with multiple users drawing multiple things, but I can't see any other alternatives as of yet. But this is one of the simpler more flexible ways of saving layers. 

We can also use just about any other javascript library that draws shapes to canvas, where we can build our own API to convert JSON/XML to Canvas objects.

## Pixijs:

Pixijs is an advanced javascript library that enables 2D canvas manipulation and functionality as well as WebGl support. So far Pixijs is the best library we found for rendering easy shape objects and manipulating the HTML canvas