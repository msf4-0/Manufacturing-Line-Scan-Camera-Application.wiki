As the proof of concept of the project, the author has implemented the system in an RFID-based Production Line. The purpose of this implementation is to control the product quality of the production line (which is engraving on a card). The quality of the card can be divided into three which are "Good," "Bad," or "No Engraving," which will be predicted by IVIS (more information about IVIS can be found [here](https://github.com/msf4-0/Integrated-Vision-Inspection-System-IVIS)) using the transfer-learning method. In this case, ResNet50v2 was selected to be the model with:
* Validation split: 20%
* Batch size: 4
* Learning rate: 0.0001
* Epochs: 15
* Optimizer: Adam

(The trained model can be found [here](https://github.com/msf4-0/Manufacturing-Line-Scan-Camera-Application/tree/main/resources/trainedModel) & the dataset can be found [here](https://github.com/msf4-0/Manufacturing-Line-Scan-Camera-Application/tree/main/resources/dataset))

Setup steps:
* Deploy the trained model in IVIS
* Select MQTT as the main image source
* Output the desired sensor within the production line using MQTT
* Initialize the MQTT broker using Node-Red (flow used in this implementation can be found [here](https://github.com/msf4-0/Manufacturing-Line-Scan-Camera-Application/tree/main/node-RED))
* Run camGUI.py, connect to the camera, and deploy

The result would look like the following:
<br />
<img src="https://github.com/msf4-0/Manufacturing-Line-Scan-Camera-Application/blob/main/resources/images/goodCardPrediction.png" width=50% height=50% />
<br />
<img src="https://github.com/msf4-0/Manufacturing-Line-Scan-Camera-Application/blob/main/resources/images/badCardPrediction.png" width=50% height=50% />
<br />
<img src="https://github.com/msf4-0/Manufacturing-Line-Scan-Camera-Application/blob/main/resources/images/noEngravingPrediction.png" width=50% height=50% />
