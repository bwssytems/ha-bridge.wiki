## Trouble Shooting Help
* "Echo or Google Home does not discover my ha-bridge?":#nodiscover

### <a name="nodiscover">Q:</a> Echo or Google Home does not discover my ha-bridge?

*A:* There are a few items to consider here.
* The first is that the main IP Address of your machine is not the one selected by the ha-bridge or that the one you entered for the `UPNP IP Address` is not the machine's main IP. Set the `UPNP IP Address` int the bridge control tab to the main IP of the machine.
* The second issue, is that you have selected a different port than 80. Most apps that try to discover the ha-bridge are expecting it to be on port 80.
* The next thing you can do is turn on `Trace UPNP Calls` in the bridge control tab. This will put out debugging information of the discovery process from the ha-bridge's point of view. Look at the IP addresses calling the bridge to see if the correct unit is finding the bridge. This is a big tool to help you figure out any issues.