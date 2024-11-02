This is one of the functionality which can be envisaged for future versions of ArchiCG.

It could relies on the advanced visualisation functionalities combined with graph visualisation and analytics libraries based on scripting which are provided with Cytoscape.js. The next figure illustrates it (this will be a gif image you can save in order to see the animation).

![image](https://github.com/user-attachments/assets/cdfadf5a-12e3-4d13-8ac2-84454af60731)

The proposed animation is quite trivial and has definitively not any interest except showing an animation which can be run in an actual model, which required only 2 or 3 lines of scripting: all the nodes to be put at the same location with a smooth animation having within a given duration.

`<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01//EN" "http://www.w3.org/TR/html4/strict.dtd">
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

</body>
</html>
`
