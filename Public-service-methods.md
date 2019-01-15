```java
mService.openSDKLog(true);
mService.registerCallback(mServiceCallback);
mService.unregisterCallback(mServiceCallback);
mService.connectBt("Y1-2FC5", "D25C6BA52FC5");
boolean isConnected = mService.isConnectBt();
int authorize = mService.isAuthrize();
String curMac = mService.getConnectedDevice();

/*
Type: 
    1, OTA firmware upgrade command: APP initiates firmware upgrade 
       command to the bracelet. At this time, the bracelet will 
       disconnect and enter upgrade mode. The phone needs to wait for 25 seconds, 
       reconnect the bracelet, and start upgrading.
    2, low power consumption 
    3, restart the bracelet 
    4, reset the data, delete the data:
    // Restart the command, currently found no use, temporarily deleted:
*/
int mService.setDeviceMode(int type);
/*
    Push the identification with a random number id.
    Push type: phone = 0, SMS = 1, WeChat = 2, qq = 3, 
               facebook = 4, skype = 5, twitter = 6, 
               what_is_app = 7, LINE=8, TALK=9
     Push title push content
*/
mService.setNotify(System.currentTimeMillis()+"",type, notifyTitle, notifyContent);

/*Set the device time. The SDK will be sent the time when it is connected.*/
int result = mService.setDeviceTime();
int result = mService.setLanguage()
/*Set 12, 24 hour system 0: 24h, 1: 12h*/
int result = mService.setHourFormat(int hourFormat);
int result = mService.sendVibrationSignal(int times);
/*Time reminder length (seconds) start hour, minute, end hour, minute*/
int result = mService.setIdleTime(int time,
                                  int startHour,
                                  int startMinute,
                                  int endHour,
                                  int endMinute);


int result = mService.setSleepTime(int startHourDayTime,
                                   int startMinuteDayTime,
                                   int endHourDayTime,
                                   int endMinuteDayTime,
                                   int startHourNightTime,
                                   int startMinuteNightTime,
                                   int endHourNightTime,
                                   int endMinuteNightTime);
/*At the beginning of the heart rate, the time interval for opening the heart rate
  is divided into units. The time for continuously turning on the heart rate is
  divided into units.
  Currently, the default interval is 15 minutes, and the interval is 2 minutes.
*/
int result = mService.setAutoHeartMode(boolean enable,
                                       int startHour,
                                       int startMinute,
                                       int endHour,
                                       int endMinute,
                                       int interval, 
                                       int duration);
/*
Type 1: Get detailed sports information for the day, range 0-27
        (for example, 0: day, 1: previous day)
Type 2: Get detailed heart rate data for the day, range 0-1
        (0: same day, 1: previous day)
Callback: onGetDataByDay, onGetDataByDayEnd
*/
int result = mService.getDataByDay(1, day);
/*Callback: onGetCurSportData*/
int result = mService.getCurSportData();
/*
    enable: true Start the real-time heart rate measurement mode.
            false Turn it off
    time: The maximum time the heart rate is turned on [seconds]
Callback: onGetSenserData
*/
int result = mService.setHeartRateMode(boolean enable,int time);
/*Callback: onGetDeviceBatery*/
int result = mService.getDeviceBatery();
/*Callback: onGetDeviceInfo*/
int result = mService.getDeviceInfo();
/*Callback: onGetBandFunction*/
int result = mService.getBandFunction()
```

#### UserProfile
```java
private int stepGoal;	// Step goal
private int height; 	/* Height (cm) (step size is calculated by 
                           height and step size formula
                        */
private int weight; 	/* Body weight (Kg) Calories are calculated 
                           from distance and weight formulas. 
                        */
private int stride; 	// Step size (cm) is temporarily unused, reserved
private int unit;  	/* Unit mode, 0: Metric, 1: Imperial (this metric 
                           system also determines the distance between 
                           the bracelet and the app. Whether the temperature 
                           is metric or not, the metric system, 
                           the distance display unit is KM, and the English distance 
                           display unit is MILE)
                        */
private int gender; 	// Gender, 0: female, 1: male
private int age;        // The age is up to 127 years old
//Ex: 
UserProfile userProfile = new UserProfile(10000, 170, 60, 50, 0, 1, 24);
```
#### DeviceProfile
```java
private boolean enableLight = false;    //Raise the hand to set the screen
private boolean enableVibrate = false;	// Vibration setting
private boolean enableQuite = false;	// Do not disturb mode
private int quiteStartHour = 0;		// Do not disturb mode start hour
private int quiteEndHour = 0;		// Do not disturb mode end hour
private int quiteStartMin = 0;		// Do not disturb mode start minutes
private int quiteEndMin = 0;		// Do not disturb mode end minutes
//Ex: 
DeviceProfile deviceProfile = new DeviceProfile(true, true, false, 20, 08, 00, 00);
