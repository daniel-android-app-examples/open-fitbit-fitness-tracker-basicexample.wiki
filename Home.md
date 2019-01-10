Welcome to the open-fitbit-fitness-tracker-basicexample wiki!
```java
private IServiceCallback mServiceCallback = new IServiceCallback.Stub() {
        @Override
        public void onConnectStateChanged(int state) throws RemoteException {
            //:
        }
        @Override
        public void onScanCallback(String deviceName, String deviceMacAddress, int rssi) throws RemoteException {
            //:
        }
        /**
         *
         * Callback interface
         * @param result: 1 success 0 failed
         * @throws RemoteException
         */
        @Override
        public void onSetNotify(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetUserInfo(int result) throws RemoteException {
            //:
        }
        @Override
        public void onAuthSdkResult(int errorCode) throws RemoteException {
            //:
        }
        @Override
        public void onGetDeviceTime(int result, String time) throws RemoteException {
            //:
        }
        @Override
        public void onSetDeviceTime(int result) throws RemoteException {
            //:
        }
}
```
