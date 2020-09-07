# AppDelegate
1. Alway run `SettingManager.shared.isFirstTimeRunApp && SettingManager.shared.isAcceptedAdsGuideLine`

`SettingManager.shared.isFirstTimeRunApp` 
`SettingManager.shared.isAcceptedAdsGuideLine` nerver set to false
``` swift
if SettingManager.shared.isFirstTimeRunApp && SettingManager.shared.isAcceptedAdsGuideLine {
    registerForRemoteNotifications()
    Application.shared.configureHomeInterface(animated: false)
} else {
    Application.shared.configureLoginInterface(animated: false)
}
```
`UserDefaults.synchronize` is deprecated
#### Config Notification
* Register remote notification
  * Get token 
     * registerUninstallAppsFlyer
     * Config FCM (Firebase Cloud Messaging)
     * Join channel to receive notification of Kireilign
#### Set first screen
#### Check update in App Store
#### Config Track Event
* TrackScreenView (Firebase Analytics), track event from a screen to a screen
* TrackEvent 
* TrackError