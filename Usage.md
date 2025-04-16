# Usage

Follow pre-requisites first then:

## 1. Set Up Your Print as Normal
- Choose your printer and filament from the imported Helio-supported presets.
- Configure your layer height, speed, infill, etc.

## 2. Enter Ambient Temperature
- In Printer Settings → Basic Information tab:  
  Find **"Initial Air Temperature"**  
  **CRITICAL**: Input your chamber air temperature (°C).

To perform an accurate thermal simulation we need you enter an accurate temperature for the environment around your print. Ideally take a measurement inside the chamber after your bed has been heated to the required temperature. Usually an enclosed chamber printer will have sensors to provide temperature. 

You MUST enter this information in the box called Initial air temperature in the printers' printer settings UI box, on the Basic Information tab below the Helio Printer ID.

Note in the case of X1E, the chamber temperature can be set, and you should enter the same setpoint temperature for the chamber temperature in the Initial air temperature box. Units are in degrees Celsius. 


## 3. Slice With Helio
- Click the arrow next to **"Slice Plate"**, choose **"Slice with Helio"**. We suggest use the Slice plate button first and if you are happy with your initial setup you can proceed to simulate.

- G-code is generated and uploaded for simulation.
- A status bar will show progress (upload → simulate → download).
- Once complete, the **thermal overlay** appears in the Preview tab. To view the result you can change the Color scheme in the preview tab to Thermal Index (mean). 

Note: The larger and more complex the object the longer the time needed to upload the gcode and do the simulation. Generally a 100x100x100 part sliced with 15-20% infill should take a few minutes to complete in the free product. A full build volume object may take 20 mins in the free simulation product. Speedups will be offered in the future via GPU based processing and general mathematical/numerical calculation efficiency improvements. 

Most initial failures may relate to network stability issues so incase of upload or download failures we ask you to try again on a more stable network.



## 4. View & Interpret
- Change the preview color scheme to **"Thermal Index (mean)"**.
- Thermal index near **0** = ideal bonding conditions.
- Values > 0 = too hot, < 0 = too cold.

## 5. Print Normally
- For actual printing, **re-slice using "Slice Plate" only** to generate clean G-code without simulation comments.

It is highly recommended not to send Helio’s annotated gcode to the printer for printing as the file size becomes much larger due to the addition of Thermal Index comments. Instead, if you are happy with the process we suggest you to do one more slice as normal (using Slice plate option not Slice with Helio) and send this gcode to the printer.

