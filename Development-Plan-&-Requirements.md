# Introduction

# MVP - 1

## Navigation

* The green pages should be implemented

![MVP-1: Site Map - Navigation ](https://github.com/Sinapse-Energia/CMS-Revolution/blob/master/CMS-Revolution-site-map.png)

## Features

### MQTT 

* The CMS-Revolution should act as a MQTT Client
* The user should be able to connect to a MQTT Broker with user / password credentials
* The user should be able to subscribe to N topics
* The user should be able to publish a message in a topic
* In background, the MQTT Client should process all the messages received trough the topics subscribed

### Devices

* Only CMC Devices: [CMC Devices](https://github.com/Sinapse-Energia/CMS-Revolution/wiki/Sinapse-Devices#cmc)
* The user should be able to create, modify and delete a CMC
* The user should be able to act in demand over CMCs.
* The user should be able to see the real time status of a CMC.
* The user should be able to see the monitored magnitudes of a CMC in real time.

## Views

### MQTT

![MQTT Connect](https://github.com/Sinapse-Energia/CMS-Revolution/blob/master/CMS-R%20-%20MQTT_Connect.png)

![MQTT Publish](https://github.com/Sinapse-Energia/CMS-Revolution/blob/master/CMS-R%20-%20MQTT_Publish.png)

![MQTT Subscribe](https://github.com/Sinapse-Energia/CMS-Revolution/blob/master/CMS-R%20-%20MQTT_Subscribe.png)

### Monitoring > Real Time

* Table with a row per CMC with CMC_NAME, CMC_ID, CMC_RADIO and last message received
* Clicking in a CMC, the next information should be displayed after the table: 
* Once selected the CMC, last 10 messages recived
* Once selected the CMC, The CMS-R will display a chart for each kind of magnitude (I, V, P..etc) with the last 24 hour measurements. 
* Each magnitude chart will display all the magnitudes of same type. Eg: for magnitude "Current" will be displayed I1, I2, I3 and IN,  for magnitude "Voltage" will be displayed U12, U23, U31, V1N, V2N and V3N and so on.
* A "user defined" chart where the user can select 3 magnitudes and in order to compare them in the last 24 hours

![Monitors - Real Time](https://github.com/Sinapse-Energia/CMS-Revolution/blob/master/CMS-R%20-%20Monitors%20_%20Real%20Time.png)

 

# MVP - 2

# Advanced features