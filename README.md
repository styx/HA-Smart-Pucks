# HA-Smart-Pucks
Home Assistant Smart Speakers based on ESP32s running ESPhome

<h2>Very much early stage. Use at own risk.</h2>

Smart Puck - HA Voice Assistant
* ESP32 S3 N16R8 / N8R2
* MAX98357A Class D Amplifier
* INMP441 Omnidirection Mic
* 5V WS2812 24LED ring (outer diameter 72mm)
* 2" 4 Ohm 3W speaker

Smart Speaker Box - HA Voice Assistant + SendSpin endpoint
* ESP32 S3 N16R8 
* MAX98357A Class D Amplifier
* INMP441 Omnidirection Mic
* 5V WS2812 8LED ring (outer diameter 27mm)
* 2" 4 Ohm 3W speaker
* PCM5102A DAC

Smart Puck

<img src="images/PXL_20260609_092055496.jpg" alt="Smart Puck" width="800">

Smart Speaker Box

<img src="images/PXL_20260608_213208450.jpg" alt="Smart Speaker Box" width="800">

Wiring Diagram for the Puck
<img src="circuit_image.png" alt="Circuit Image" width="800">

Wiring Diagram for the Puck without the LED ring (N16R8)
<img src="circuit_image-no-ring.svg" alt="Circuit Image without the LED ring" width="800">

* Connect the mic's L/R pin to 3V3. Left unconnected, it puts noise on both channels and the wake word stops working.
* If the board restarts when it speaks (brownout), add the capacitor, use a better cable or charger, or lower `volume_max`.

Wiring Diagram for the Box
<img src="circuit_image-smart-box.png" width="800">
