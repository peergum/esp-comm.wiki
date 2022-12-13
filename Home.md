<img alt="esp-comm-logo" src="https://user-images.githubusercontent.com/2577472/205791621-a869b8e3-578b-4a78-996d-b14caae48259.png" width="200" align="right"/>

# esp-comm wiki

## Introduction

_tl;dr_ Maybe check for someone who has used this component and describe it in a YouTube video with a bunch of ads on the way. Sorry I'm not into learning through videos, so I won't do that myself. My motto is RTFM, I'm old school, too bad...

_Everyone else:_

Please check the main repository page for information on how to install the component in your project. This wiki is focused primarily on how to use the component.

***

I'm building the component such a way you can use it very simply as a whole, or through direct access to the part you need. I'm using this component myself in my own project, and also I'll most likely be including it in projects I develop as a freelancer, because why reinvent the wheel, right?

Don't forget: this is a work in progress. I'm doing it on my free time - instead of enjoying TV in the evening... oh, wait, I do that at the same time, LOL. Don't pressure me into new features, fixes or what, unless you sponsor me or donate, obviously.

## Here we go

### How to use this

#### 1. Quick and simple

So, if you need something simple for your project, then use some of the top classes, e.g. "CaptivePortal" (TBD), "WebServer", "Wifi" (through the "wifi" instance), etc...

#### 2. Deep and detailed

If you need to get deeper into details, use the lower classes, "TCPClient", "UDPClient", "IPAddress", "UPnP",...

### Examples

(TBD)

### Reference

## Classes (Top layer)

### Wifi

This class is used to handle all Wifi stuff, from connection to disconnection, STA [station] or [AP] accesspoint  mode, SSID scanning, etc...

#### Usage

(TBD)

### WebServer

...

### CaptivePortal

...

## Classes (Bottom layer)

### TCPClient

...

#### Usage

```
TCPClient client;
char *wBuffer = "something";
char rBuffer[1024];
IPAddress ipAddress(192,168,1,1);
if (client.connect(ipAddress,80)) {
 client.write(wBuffer,sizeof(buffer));
 while (client.available()) {
  client.read(rBuffer,sizeof(rBuffer));
 }
 client.close();
}
```

### IPAddress

```
IPAddress ipAddress1(192,168,1,1);
IPAddress ipAddress2; // ipNull address
ipAddress2.fromChar("192.168.2.1");
printf("%s",ipAddress1.toChar());
```

### UDPClient

### UPnP

### WebServer

### FileServer

### FirmwareUpdater

### Config

### SoftTimer

