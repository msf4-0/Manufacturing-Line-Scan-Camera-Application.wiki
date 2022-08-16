## Home Page
* This page displays critical information regarding the selected camera and lighting.
* A link (leading to the product page) is attached for more information.

## Calculator Page
* Should Object Speed, Working Distance, or Exposure Time is unknown, this page will ask the user to fill in the other two known parameters (e.g., To calculate the required object speed, the user will need to provide the value of working distance and exposure time). Once the parameters have been filled, the result should automatically show up.
* To apply this calculated parameter, click on the "Apply parameters above" button.
* Link to the detailed calculation can be found [here](https://github.com/msf4-0/Manufacturing-Line-Scan-Camera-Application/blob/main/resources/documents/parameters_calculation.pdf).

## Parameters Adjustment Page
* By default, below are the values for each parameter:
  1. Exposure time = 98 microseconds
  2. Working Distance = 195.00 mm
  3. Black level = 50
  4. Gain = 2047
  5. Center X = True
  6. Height = 3000 pixels
  7. Width = 7743 pixels
  8. Camera trigger delay = 2.3 seconds
  9. Image thresholding = Yes
  10. Image threshold value = 110
* Click the "Apply parameters above" button to apply the adjusted parameters.
* If image thresholding is "yes," the user should be able to change the thresholding value (between 0 to 255).

## Deployment
* To deploy the camera, go to the deployment page.
* Click the "Connect" button.
* Check the "Deploy" checkbox. After this step, the image acquisition should run continuously until the "Deploy" checkbox is unchecked.
* The image will be captured after a signal comes from the sensor, which will be sent through MQTT.
* Once the image has been captured, it will automatically be saved and sent to IVIS to be predicted.