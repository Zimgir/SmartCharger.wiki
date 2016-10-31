This repository only includes the code. I might add the schematics for the module later.

This is a project I did for fun and a solution to allow myself to leave the phone charging overnight without thinking about reducing battery life by overcharging.

A hardware/software solution to extend battery life when leaving the phone charging for long periods of time. The Android app allows the user to select the minimum charge % at which the phone should be charged too. The app runs a service which monitors the charging process. The service starts charging only once the battery charge drops below the selected charge % instead of the default 99%. This is a achieved by communicating with a module which is connected between the charger and the phone. The module turns charging on or off according to the apps request. This automatically disconnects your charger as requested by the phone when it reaches 100% so you don't have to worry about that. This should extend the battery life by preventing overcharging.

![](https://github.com/Zimgir/SmartCharger/blob/master/Smart%20Charger.png?raw=true)
