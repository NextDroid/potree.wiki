Welcome to the potree wiki!

Background Knowledge and References (from email to interns on ramp up): 


So these are a list starting points for you to take a look through. This is definitely more than a few days' worth of things to look over, but if you could try to just a get a high-level familiarity with as much as possible in the next couple days that would be great. I threw in a few links here and there, but mostly I would suggest just looking things up, so I really I just tried to provide starting points for you. Main topics to look at would be: 

Javascript:
- Maybe a quick refresher in Javascript (just look over the basics - don't worry if you haven't worked much with this language, it's easy to look things up as needed or ask if you have any questions)
- Pay attention to ArrayBuffers and DataViews 
- Maybe also callback functions 
- XmlHTTPRequests (look up what these are and how to send them)

HTML/CSS (if you don't have any prior experience):
 - the standard hello world is something like a webpage with a button that displays a popup when you click it - if you can do this that is enough background
 - know how to use the debug console in chrome/firefox (ctl+shift+i)

Three.js:
- Geometries/BufferGeometries
- Attributes/BufferAttributes (heavily used)
- Materials (know what these are and what properties they provide to a geometry)
- Mesh (the basic gist is that Mesh = Geometry + Material)
 - Also look at how to set individual properties of a mesh object (like rotations/positions/etc...)
- Camera (just take a look through it's properties)
- Scene (this is basically the standard environment object inside which all your meshes are placed - know how to add meshes to a scene)
- Shaders (good to know, but not the most intuitive at first - I wouldn't spend too much time looking at this)
- For this the hello world example is a rotating cube on screen 
- It's also worth looking at the examples page here just to get a feel for what you can do with Three.js: https://threejs.org/examples/

Potree:
- Look at the examples: 
  - play around with the examples here: http://potree.org/
  - look at the source code for the examples: https://github.com/potree/potree/tree/develop/examples 
- The source code in JS is a little difficult to follow, but worth just poking around in: https://github.com/potree/potree/tree/develop/src
- Useful information in the readme's here: https://github.com/potree/potree/tree/develop/docs

PotreeConverter:
- Look at source code on github: https://github.com/potree/PotreeConverter
- Try to build and run this code (I can give you some sample data)