```java
mService.openSDKLog(true);
mService.registerCallback(mServiceCallback);
mService.connectBt("Y1-2FC5", "D25C6BA52FC5");
boolean isConnected = mService.isConnectBt();
int authorize = mService.isAuthrize();
String curMac = mService.getConnectedDevice();
```
