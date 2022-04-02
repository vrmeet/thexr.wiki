Documentation for TheXR.space

Sequence Diagram for JS interactions between initial page load, first choice interaction and emitting the first event.  

![image](https://user-images.githubusercontent.com/128769/161397230-c711de3c-9f77-455a-8be3-c7844a189184.png)

A user can 'join' a space by making a choice.  First the page is loaded and orchestrator is the entry point, the class that loads just about everything else.  An HTML modal is presented using svelte, overlayed on top of the canvas.  Babylon engine, the camera and the loop have already started and are mounted to the canvas already at that point, however the canvas does not have the focus.  Once the user makes a choice by clicking on either 'enter' or 'observe', an event is emitted locally to ourselves (to signalHub, not featured in this diagram due to space limitations).  Space broker will then take that event to mean we can connect to the channel now.  This saves some resources so that if the window is open without a first interaction then no resources on the server are taken up.  Joining the channel does not yet mean 'entering a space', for that we need to receive an event in the event stream.  Once the channel is connected, space broker than then fire an event of 'enter', providing the cameras position and rotation.


