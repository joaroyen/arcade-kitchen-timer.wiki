The enclosure is designed in [Autodesk Fusion 360](https://www.autodesk.com/products/fusion-360/overview). This is a commercial application with a free license for makers. You can access this model
* [from Autodesk's site](http://a360.co/2l8xXPH)
* [open the archived model in Fusion 360](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/enclosure/Mini%20Enclosure%20v9.f3d)
* print the [top stl file](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/enclosure/Enclosure%20Top.stl) and [case stl file](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/enclosure/Enclosure%20Case.stl).

![3D render of Mini Arcade Timer enclosure](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/mini-enclosure-render.png)

This is a two part model enclosing the [PCB](Electronics), and featuring support for 3 push buttons, 2 * AA batteries, rubber feet, M# 50 mm screws with inserts and Allen key for opening the enclosure.
![3D render of Mini Arcade Timer enclosure - Open](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/mini-enclosure-render-open.png)

The stl files should be fine if you have the same components as me and a printer with the same tolerances as my [Original Prusa i3 MK2S](https://shop.prusa3d.com/en/3d-printers/59-original-prusa-i3-mk2-kit.html), but you can tweak the model parameters of the Fusion 360 modes to fit your parts and your printer. Keep in mind that you can print cutouts of the model using your slicer to test tolerances before printing the whole model.


The bottom part do not need any support during 3D printing, but the top part require support under the frame for the display. I use the Prusa3D Slic3r by default, but when support is required, I prefer Simplify 3D to add manual support. This screenshot from Simplify 3D shows the support in red under the display frame:
![Enclosure top 3D print support](https://github.com/joaroyen/arcade-kitchen-timer/blob/master/docs/img/mini-enclosure-top-support.png)

Automatic support is not recommended on any of the parts because in my experience, the Prusa i3 MK2S do not need any other support than under the display to print fine. Auto support in both Slic3r and Simplify 3D added support in places that do not need them and it was difficult to remove cleanly.
