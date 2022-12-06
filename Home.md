<img alt="esp-comm-logo" src="https://user-images.githubusercontent.com/2577472/205791621-a869b8e3-578b-4a78-996d-b14caae48259.png" width="200" align="right"/>

# esp-comm wiki

## Classes

### Wifi

### TCPClient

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

