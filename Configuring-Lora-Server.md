## Configuring Lora Server


### Add Network Server
_Add Server name and Server with the following parameters_
```
DWIM
localhost:8000
```
![](https://github.com/jordy33/loraserver/blob/master/setup/02.AddNetServer.png?raw=true)

_Click in the server Name (Have a look below)_
![](https://github.com/jordy33/loraserver/blob/master/setup/03.ClickDWIM.png?raw=true)

_Select Gateway Discovery tab_
![](https://github.com/jordy33/loraserver/blob/master/setup/04.ClickGatewayDisc.png?raw=true)

_Enable gateway Discovery_
![](https://github.com/jordy33/loraserver/blob/master/setup/05.EnablegatewayDisc.png?raw=true)

_In the Left Panel click Gateways and Click the plus sign to add a Gateway._
![](https://github.com/jordy33/loraserver/blob/master/setup/06.AddGateway.png?raw=true)

_In the Left Panel click Device Profiles and then click on create_
![](https://github.com/jordy33/loraserver/blob/master/setup/07.AddDeviceProfile.png?raw=true)

_In the Left Panel click Applications and then click create_
![](https://github.com/jordy33/loraserver/blob/master/setup/08.CreateAplication.png?raw=true)

_Click the plus sign to create a Device for the application_
You can get the Device EUI. Consulting your Device with AT commands:
```
AT+ID
+ID: DevAddr, 01:A0:8D:29
+ID: DevEui, 47:5A:C8:68:00:39:00:29
+ID: AppEui, 52:69:73:69:6E:67:48:46
``` 
![](https://github.com/jordy33/loraserver/blob/master/setup/09.CreateDevice.png?raw=true)

_Select The Activation tab and add the device address, Network Session Key and Application Session to activate_
```
NETWORK SESSION KEY
2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
APPLICATION SESSION KEY
2b 7e 15 16 28 ae d2 a6 ab f7 15 88 09 cf 4f 3c
```
![](https://github.com/jordy33/loraserver/blob/master/setup/10.ConfigActivation.png?raw=true)

_Select Integrations tab and click Create_
![](https://github.com/jordy33/loraserver/blob/master/setup/11.CreateIntegrations.png?raw=true)

_Select HTTP integration_
![](https://github.com/jordy33/loraserver/blob/master/setup/12.TypeOfIntegrations.png?raw=true)

_Configure the Integration_
![](https://github.com/jordy33/loraserver/blob/master/setup/13.ConfigIntegrations.png?raw=true)

### Configure the Radio in the Device
Display Channels command:
```
AT+CH
```
Response
```
+CH: 3; 0,868100000,DR0,DR5; 1,868300000,DR0,DR5; 2,868500000,DR0,DR5; 
```
Delete channel command:
```
AT+CH=1, 0
AT+CH=2, 0
AT+CH=3, 0
...
AT+CH=71, 0
```
Configure 7 channels to the Radio with the following commands:
```
AT+CH=0, 902.3,DR0,DR3
AT+CH=1, 902.5,DR0,DR3
AT+CH=2, 902.7,DR0,DR3
AT+CH=3, 902.9,DR0,DR3
AT+CH=4, 903.1,DR0,DR3
AT+CH=5, 903.3,DR0,DR3
AT+CH=6, 903.5,DR0,DR3
AT+CH=7, 903.7,DR0,DR3
```
Send a Package
```
at+mode=lwabp
at+dr=1
AT+CMSGHEX="d8 37 be df ce bf 3e 74 a0 63 a5 78 84 4a"
```

### Check Received Data:

![](https://github.com/jordy33/loraserver/blob/master/setup/14.LiveData.png?raw=true)

![](https://github.com/jordy33/loraserver/blob/master/setup/15.lorawanframes.png?raw=true)

![](https://github.com/jordy33/loraserver/blob/master/setup/16.Downlink.png?raw=true)

