# Introduction

Here are explained the Sinapse Devices to be managed through the CMS. Each device explanation contains at least four parts:

- Static Data
- Operation Data
- Features
- MQTT API

# CMC 

This device is normally installed in a control panel of a electrical installation, mostly are lighting installations. 
The CMC speaks the Sinapse MQTT protocol, easing actuation over it and its monitoring. 
The CMC contains up to 7 relays and several analog / digital IO that ease the installation of third party sensors and actuators.

## Static Data

| Name | Type | Required | Comment | 
|----------------|-----|----|---- |
| Name | text | Y |  | 
| ID_Code| text | Y |  |
| ID_Communication| text| Y | |
| Location| text | Y |  |
| Longitude| double | Y |  |
| Latitude| double | Y |  |
| Altitude| double | Y |  |
| Date_Installation| timestamp | Y |  |
| Circuit_Number| integer | Y | Number of circuits managed by the CMC. Minimum = 0, Maximum = 7  |
| Name_Street| text | N |  |
| Number_Street| text | N |  |
| Power_Installed| text | N |  |
| Power_Contracted| text | N |  |
| ID_Supply_Contract| text | N |  |
| Clock_Brand| text | N |  |
| Clock_Model| text | N |  |

## Operation Data

TBD

## Features

TBD

## MQTT API

### TOPICS

**From CMS-Revolution point of view**

| Type | Topic | Messages | Comment | 
|----------------|-----|----|---- |
| PUBLISH | {INSTALLATION_NAME}/CMC/ACT/{CMC_ID}  | TBD | CMS publish a message in order to act over the CMC with CMC_ID |
| SUBSCRIPTION | {INSTALLATION_NAME}/CMC/MEASUREMENTS  | TBD | CMS receives responses to on demand questions |
| SUBSCRIPTION | {INSTALLATION_NAME}/CMC/PERIODIC  | TBD | CMS receives responses to periodic questions |
| SUBSCRIPTION | {INSTALLATION_NAME}/CMC/ALERTS  | TBD | CMS receives alerts calculated in the CMC device  |
| SUBSCRIPTION | {INSTALLATION_NAME}/CMC/DEBUG  | TBD | CMS receives debug messages from CMC  | 

**Explanation of variables**

* INSTALLATION_NAME : Is the identification of a concrete project. Each CMS-Revolution instance have an INSTALLATION_NAME
* CMC_ID: Is the ID_Communication of the CMC. Each CMC has a communication ID. Normally is the 6 last digits of the transceiver MAC. It can be also a Broadcast ID where all the CMCs are listening, used normally to act over all the CMCs of an installation at the same time


 

### MESSAGES
 