This is one of the functionality which can be envisaged for future versions of ArchiCG.

It could relies on the advanced visualisation functionalities combined with graph visualisation and analytics libraries based on scripting which are provided with Cytoscape.js. The next figure illustrates it (this will be a gif image you can save in order to see the animation).

![image](https://github.com/user-attachments/assets/cdfadf5a-12e3-4d13-8ac2-84454af60731)

The proposed animation is quite trivial and has definitively not any interest except showing an animation which can be run in an actual model, which required only 2 or 3 lines of scripting: all the nodes to be put at the same location with a smooth animation having within a given duration.
```
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
<html>
<head>

<meta http-equiv="Content-Style-Type" content="text/css">
<title></title>
<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2022.7">
<style type="text/css">
p.p1 {margin: 0.0px 0.0px 0.0px 0.0px; font: 10.0px 'Courier New'}
table.t1 {border-collapse: collapse}
td.td1 {padding: 0.0px 5.0px 0.0px 5.0px}
</style>
</head>
<body>

cy.nodes().forEach(function( node, i ){  node.animate ({position: {x: 100, y: 100}}, {duration: i*1000})});
--

</body>
</html>
```
The data associated to each model element could be eventually changed and the same animation script applied to it, being MS PowerPoint animation or MS Excel macro similar. It will of course depends on the nature of the automated operations and to their adherence to specific and explicit data their descriptions require. E.g. if you specify a precise positioning for each node with explicitly given coordinates, there will be an issue if you try to position a node that doesn’t exist or isn’t displayed. The idea is also to prevent coding when possible when willing to create animations, as not all the targeted ArchiMateCG users are developers.

A demonstration tool, “Animation” will be provided  with the next version of ArchiCG. It will be really a pre-alpha version, and it is just a hook for future potential features related to animations creating values for the architectural description supported by ArchiCG.

In order to have an idea on how it can contribute to explaining model based approaches relying on ArchiMate for deploying new capabilities contributing to end to end process, a video will be made available, and eventually similar demonstrations will be made available.

