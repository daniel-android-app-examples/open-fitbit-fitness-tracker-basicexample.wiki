Welcome to the open-fitbit-fitness-tracker-basicexample wiki!
```java
private IServiceCallback mServiceCallback = new IServiceCallback.Stub() {
        @Override
        public void onConnectStateChanged(int state) throws RemoteException {
            //:
        }
        @Override
        public void onScanCallback(String deviceName, String deviceMacAddress, int rssi) 
                    throws RemoteException {
            //:
        }
        @Override
        public void onGetDeviceInfo(int version, String macaddress, String vendorCode,
                                    String productCode,int result) throws RemoteException {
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
        @Override
        public void onSetDeviceInfo(int result) throws RemoteException {
            //:
        }
        @Override
        public void onAuthDeviceResult(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetAlarm(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSendVibrationSignal(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetDeviceMode(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetHourFormat(int result) throws RemoteException {
            //:
        }
        @Override
        public void setAutoHeartMode(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetPhontMode(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetSleepTime(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetIdleTime(int result) throws RemoteException {
            //:
        }
        /**
         * 
         * @param type: type = 1, the phone vibrates and rings
         *              type = 2 phone photo. Hang up the phone 
         *              type = 4
         *              type = 5, the bracelet requests weather data from the APP.
         * @throws RemoteException
         */
        @Override
        public void onGetDeviceAction(int type) throws RemoteException {
            //:
        }
        /**
         *
         * @param battery: 0-100 percent
         * @param status: 0 is not charging, 1 is charging
         */
        @Override
        public void onGetDeviceBatery(int battery,int status) throws RemoteException {
            //:
        }
        /**
         * Callback
         * @param type: Valid return values ​​are based on type
         *          Type = 0 current motion information
         *              The valid values ​​returned are:
         *              current timestamp of the bracelet, in seconds,
         *              current step,
         *              current distance (meter),
         *              current calorie (Kcal),
         *              current sleep time (seconds)
         *          Type = 1 current total exercise time information
         * @param timestamp: current timestamp, in seconds
         * @param step: current step
         * @param distance: current distance (meters)
         * @param cal: current calories (KCal)
         * @param cursleeptime: current sleep time (seconds)
         * @param totalexercisetime: current total exercise time
         * @param steptime: current step time
         * @throws RemoteException
         */
        @Override
        public void onGetCurSportData(int type, long timestamp, int step, int distance,
                                      int cal, int cursleeptime, int totalexercisetime,int steptime) throws 
                    RemoteException {
            //:
        }
        /**
         * @param type: 1 Motion information, 2 Sleep information, 3 Heart rate information
         * @param timestamp: Timestamp (seconds)
         * @param stepsOrSleepQlty:
         *      When type = 1 step is the number of steps,
         *                        heart rate is 0 (invalid)
         *      When type = 2 step is sleep quality data.
         *                        If  0 indicates no record or no sleep,
         *                        the range of values when recording is (1-100).
         *                        100 for the best sleep quality, 1 for the worst sleep quality)
         *                        Heart rate 0 (invalid)
         *      When type = 3, step is 0 (invalid),
         *                       heartrate is the heart rate value
         * @param heartrate: heart rate
         * @throws RemoteException
         */
        @Override
        public void onGetDataByDay(int type,long timestamp,int stepsOrSleepQlty,int heartrate)
                throws RemoteException {
            //:
        }
        @Override
        public void onGetDataByDayEnd(int type ,long timestamp) throws RemoteException {
            //:
        }
        /**
         * @param type: type = 1, the phone vibrates and rings
         *              type = 2 phone photo. Hang up the phone
         *              type = 4
         *              type = 5, the bracelet requests weather data from the APP.
         * @throws RemoteException
         */
        @Override
        public void onGetDeviceAction(int type) throws RemoteException {
            //:
        }


}
```
