```java
    private IRemoteService mService;
    private ServiceConnection mServiceConnection = new ServiceConnection() {
        @Override
        public void onServiceConnected(ComponentName name, IBinder service) {

            mService = IRemoteService.Stub.asInterface(service);
            try {
                //mService.openSDKLog(true);
                mService.registerCallback(mServiceCallback);
                mService.connectBt("Y1-2FC5", "D25C6BA52FC5");
                boolean isConnected = mService.isConnectBt();
                if(isConnected == false) {
                    //:
                }
                else {
                    int authorize = mService.isAuthrize();
                    if(authorize == 200) {
                        String curMac = mService.getConnectedDevice();
                    }
                }
            } catch (RemoteException e) {
                e.printStackTrace();
            }
        }
        @Override
        public void onServiceDisconnected(ComponentName name) {
            mService = null;
        }
    };
```