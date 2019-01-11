```java
private IServiceCallback mServiceCallback = new IServiceCallback.Stub() {
        /**
         * @param state: 0: not connected
         *               1: in the connection
         *               2: Connected
         * @throws RemoteException
         */
        @Override
        public void onConnectStateChanged(int state) throws RemoteException {
            //:
        }
        @Override
        public void onScanCallback(String deviceName, String deviceMacAddress, int rssi) 
                    throws RemoteException {
            //Some how find the device you want to connect with
            mService.connectBt("Y1-2FC5", "D25C6BA52FC5");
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
        @Override
        public void onSetLanguage(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSendWeather(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetAntiLost(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetBloodPressureMode(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetGoalStep(int result) throws RemoteException {
            //:
        }
        @Override
        public void onSetDeviceHeartRateArea(int result) throws RemoteException {
            //:
        }
        /**
         * 
         * @param type: type = 1, the phone vibrates and rings
         *              type = 2 phone photo.  
         *              type = 4 Hang up the phone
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
         *
         * @param heartrate [Bpm]
         * @param Systolicpressure [mm Hg]
         * @param Diastolicpressure [mm Hg]
         * @param Oxygen
         * @param Fatiguevalue
         * @throws RemoteException
         */
        @Override
        public void onReceiveSensorData(int heartrate, int Systolicpressure, 
                      int Diastolicpressure, int Oxygen, int Fatiguevalue) throws RemoteException {
            //:
        }
        /**
         * Note that after successfully entering the heart rate mode, 
         * the bracelet will send this message to the mobile app at a certain interval.
         * @param result: return start\close result
         * @param timestamp: current wrist timestamp [seconds]
         * @param heartrate: heart rate value
         * @param sleepstatus: current sleep state 0x00-0x03, 
         *                0 no sleep 3 is the best sleep quality, 1 is the worst sleep quality
         * @throws RemoteException
         */
        @Override
        public void onGetSenserData(int result, long timestamp, int heartrate, int sleepstatus)
                throws RemoteException {
            //:
        }
        /**
         *
         * @param flag: 0: no data or return failure 1: in transmission 2: transfer completed
         * @param recorddate: time, the format is yyyy-MM-dd HH:mm:ss
         * @param mode: Sports mode values ​​and corresponding modes:
         *           0 is not in sport mode
         *           1 walking mode
         *           2 running mode
         *           3 cycling mode
         *           4 climbing mode
         *           5 swimming mode
         * @param value: value, in walking, running and climbing mode mode,
         *             OO, PP high 4 digits, for this minute step, 
         *             in other modes, calories, calories example: 86 kcal
         * @throws RemoteException
         */
        @Override
        public void onGetMultipleSportData(int flag, String recorddate,int mode, int value)
                throws RemoteException {
            //:
        }
        /**
         * Callback
         * @param type: 1: heart rate 2: blood pressure oximetry
         * @param state:1: open 0: off
         * @throws RemoteException
         */
        @Override
        public void onSensorStateChange(int type, int state)
                throws RemoteException {
            //:
        }
        /**
         * @param mode: current sport mode, 0 is not in multi-sport mode
         * @param recorddate: time, the format is yyyy-MM-dd HH:mm:ss
         * @param step: current steps value in walking, running, climbing mode, invalid in other modes
         * @param cal: current calorie value [Kcal]
         * @throws RemoteException
         */
        @Override
        public void onReadCurrentSportData(int mode, String recorddate, int step,
                                           int cal) throws RemoteException {
            //:
        }

        /**
         * NOT WELL-DOCUMENTED -----
         * @param result: result =1 success, result = 0 failed
         * @param results: []List: List of function switches true or false.         *
         *          [] Whether to open the WeChat motion function, non-zero, open
         *          [] Whether to open the metric system, not 0, open
         *          [] Whether to open the weather forecast
         *          [] Whether to open 12 hours, 24 hours switch
         *          [] Whether to open the anti-lost option
         *          [] Whether to open the blood pressure option, 
         *              turn on the blood pressure, blood oxygen and fatigue are turned on
         *          [] Whether to turn on the heart rate option
         *          [] Whether to turn on the sleep time setting option
         *          [] Whether to open the sunrise sunset time display function
         *          [] Is there an ECG function?
         *          [] Is there a temperature detection function?
         *          [] Is there a call rejection feature?
         *          [] Does the bracelet have GPS function?
         *          [] Whether with walking mode
         *          [] Whether with running mode
         *          [] Whether there is cycling mode
         *          [] Whether with mountaineering mode
         *          [] Whether with swimming mode
         *          [] Whether with heart rate interval setting function
         * @throws RemoteException
         */
        @Override
        public void onGetBandFunction(int result,boolean[] results) throws RemoteException {
            //:
        }
}
```
