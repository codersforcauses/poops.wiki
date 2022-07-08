## Figma

The Figma design can be found [here](https://www.figma.com/file/wNPsWJtPY9RVGQ6sytk2jZ/POOPs?node-id=0%3A1)

## Schema

* Name: string(100)
* Phones: string(250)
* Free text during editing - sometimes these will say things like "Speak to her daughter Anne on 0400 000 000"
[once saved, preferably then rendered with <a href="sms:..."> where mobile number(s) can be detected within the string, or <a href="tel:..."> for others]
* Email: string(250), read-only view rendered with <a href="mailto:...>
* Tags: string(250)
Multi-select plus custom new tags.  These to be used for grouping / search tags similar to "Labels" in Google Contacts.
Default initial tag options: Clients, Coordinator, Volunteers.
* Address: string(250)
[nice to have Directions button for Apple Maps for iOS devices, Google Maps on others]
* Region: multi-select options (& codes)
Armadale (ASJ), Busselton (BN), Central (C), Coastal South (CS), Eastern (E), Northern (N), Preston (PR), Southern (S), Western (W)
New contact Region should default to user profile region.
* [Picture: url or base-64 encoded]
* Pets: string(250)
* Notes: string(max)