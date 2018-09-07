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

## Features

## MQTT API
 