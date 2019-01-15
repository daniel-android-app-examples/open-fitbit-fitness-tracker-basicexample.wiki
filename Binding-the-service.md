```java
    Intent intent = new Intent(IRemoteService.class.getName());
    intent.setClassName("com.your.package.name", "com.your.package.name.SampleBleService");
    bindService(intent, mServiceConnection, BIND_AUTO_CREATE);


    private IRemoteService mService;
    private ServiceConnection mServiceConnection = new ServiceConnection() {
        @Override
        public void onServiceConnected(ComponentName name, IBinder service) {
            mService = IRemoteService.Stub.asInterface(service);
            try {
                //mService.openSDKLog(true);
                mService.registerCallback(``` mServiceCallback ```java);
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