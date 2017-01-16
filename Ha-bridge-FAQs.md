### General FAQs
* "Why did you build this Home Automation Bridge?":#why
* "What does the ha-bridge integrate/work with?":#workswith
* "Can voice commands other than: ON, OFF and DIM be used?":#commands
* "Can I change Alexa's reply from 'OK' to something else?":#reply
* "Can I get Alexa to respond with information, like temperature or device state?":#response
* "Can I use the ha-bridge with official and third party apps that work with Philips HUE?":#apps
* "How come the Philips HUE app ver 2 will create rooms with the ha-bridge?":#HUEv2
* "Can I use Homebridge and/or Apple HomeKit devices with the ha-bridge?":#Hb_Hk

### General

#### <a name="why">Q:</a> Why did you build this Home Automation Bridge?

*A:* This bridge was built to help put the Internet of Things together.

#### <a name="workswith">Q:</a> What does the ha-bridge integrate/work with?

*A:* The ha-bridge has helpers to build devices for the gateway for the Logitech Harmony Hub, Vera, Vera Lite or Vera Edge, Nest and the ability to proxy all of your real Hue bridges behind this bridge.  Alternatively the Bridge supports custom calls as well using http/https/udp and tcp such as the LimitlessLED/MiLight bulbs using the UDP protocol. Binary data is supported with UDP/TCP.  Also Script or Command Execution are supported as well. 

#### <a name="commands">Q:</a> Can voice commands other than: ON, OFF and DIM be used?

*A:* NO, the ha-bridge emulates a Philips HUE bridge.  The interactions between a Philips HUE and and Amazon Echo are determined by Philips and Amazon.  They are not changeable by the ha-bridge, so only: ON, OFF and DIM verbal commands are available.

#### <a name="reply">Q:</a> Can I change Alexa's reply from 'OK' to something else?

*A:* NO, the ha-bridge emulates a Philips HUE bridge.  The default response by Alexa for Philips HUE    is 'OK' and is not changeable by the ha-bridge.  

#### <a name="response">Q:</a> Can I get Alexa to respond with information, like temperature or device state?

*A:* NO, the ha-bridge emulates a Philips HUE bridge.  The default response by Alexa for Philips HUE    is 'OK' and is not changeable by the ha-bridge.  

#### <a name="apps">Q:</a> Can I use the ha-bridge with official and third party apps that work with Philips HUE?

*A:* YES, the ha-bridge can be discovered and used by most official and third party apps that work with Philips HUE.  Note that if automatic discovery of the ha-bridge by the app fails, you may need to use manual IP entry in the app.  This is rarely necessary, as most if not all apps will auto discover the ha-bridge.

#### <a name="HUEv2">Q:</a> How come the Philips HUE app ver 2 will create rooms with the ha-bridge?

*A:* NO, the ha-bridge only emulates the Philips HUE bridge functionality, not the memory at this time.  You can configure one device on the ha-bridge using the the [Multiple Call Construct](https://github.com/bwssytems/ha-bridge#multiple-call-construct) to replicate rooms.

#### <a name="Hb_Hk">Q:</a> Can I use Homebridge and/or Apple HomeKit devices with the ha-bridge?

*A:* Not yet, however connectivity between Homebridge and/or Apple HomeKit has been requested a few times.  We are currently looking at [how Homebridge automatically finds the udp and/or tcp commands](https://github.com/bwssytems/ha-bridge/issues/366) and configures for the user.