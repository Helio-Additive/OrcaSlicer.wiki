The Thermal Quality Index (TQI) is a performance metric that evaluates how well a specific part and material combination is printed, based on the thermal conditions during the printing process, the geometry of the part and the physics behavior of the material.

TQI predicts the likelihood of thermal-related issues in a print, such as warping, poor layer adhesion, residual stress buildup, etc...

These issues arise from how different regions of the part cool during printing. Cooling behavior directly affects inter-layer bonding and internal stresses. By tuning the TQI, you can minimize these negative effects and improve the overall mechanical performance of the printed part.

TQI values range from +100 to -100, with:
* +100 (Red): Too hot – risk of collapse or overheating defects
* -100 (Blue): Too cold – weak bonding and risk of cracking
* 0 (Green): Optimal – the "Goldilocks zone" for best performance

In OrcaSlicer Helio Inside you can select the TQI from the drop down menu, similar to how you would look at fan speeds or flow.

TQI is not a fixed value. It depends on both the material and the geometry of the part. Materials vary in thermal properties like heat capacity and flow behavior. Features like overhangs and bridges naturally require cooler printing and may appear slightly blue. This is acceptable and expected.

When simulating a print, you might notice that settings which usually “look fine” can result in areas that are slightly red or blue. Mild deviations from green often don’t cause visible defects, however, striving to keep most of the part in the green zone will typically yield stronger, more reliable prints.
