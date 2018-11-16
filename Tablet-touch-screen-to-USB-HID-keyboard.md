I saw the Youtube video of the Intellikeys tear down while looking for something else. I sketched out an idea to use tablet touch screens to generate USB keyboard output. The system diagram shows the overall flow. This does not use the Intellikeys hardware but provides, at least to my limited understanding, similar capability.

When the user touches an area of the screen the web app written in HTML, CSS, and Javascript sends the touch location over a websocket to the ESP8266 web server. The ESP8266 decides what key and mouse events to generate. Since the ESP8266 does not have USB hardware, it sends a message out its UART to the Trinket M0. When the Trinket M0 receives the message on its UART, it sends key and mouse events out its USB hardware to the computer.

I sketched out Arduino code that proves this can work but it is not usable by non-coders. I can post the code but it just proves the data flow works.

Hardware components
* Adafruit Trinket M0
* Adafruit Huzzah ESP8266

Pro: Lots of tablet hardware now and in the future. The Intellikeys hardware is no longer manufactured so will eventually die out.

Con: Creating an overlay designer that downloads overlays (perhaps a JSON file?) into the ESP8266 is not a trivial task.

If this is out of scope or I should not be posting here, it is ok to delete this page.

I just realized I cannot post images so here is the plain text system diagram.

```
      Tablet web browser
               |
             WiFi 
               |
        ESP8266 web server
               |
             UART
               |
          Trinket M0
               |
              USB
               |
            Computer
```


