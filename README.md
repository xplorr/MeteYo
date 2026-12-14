MeteYo - Weather Forecast Meteograms for Android
------------------------------------------------

Copyright © 2026 by XPloRR (xplorr@live.com) (https://bit.ly/meteyo)

Introduction
------------

MeteYo is a compact weather app that shows a 14-day forecast as a set of meteograms: one overview panel with the daily weather, followed by hourly graphs for temperature, precipitation, sunshine, wind and more.

Instead of reading long lists of numbers, you see the whole forecast at a glance: seven days next to each other, stacked in panels with a dark theme, and a simple swipe to the left reveals the next seven days.

MeteYo uses the free Open-Meteo weather API (https://open-meteo.com). It retrieves the daily and hourly forecast for your device location, or for any place you search by name, and draws everything locally on your Android device. No account or API key is required.

![Application screenshot](images/screenshot1-s.jpg)

![Application screenshot](images/screenshot2-s.jpg)

![Application screenshot](images/screenshot3-s.jpg)

Features
--------

• 14-Day Forecast: Seven days per screen starting today, swipe left to see days 8 to 14. Tap a day to open its detail view.

• Fixed Overview Panel: Always visible at the top with, for each day, the day name, date, weather icon, minimum and maximum temperature, the average humidity (optional), the expected rain (amount in mm/inch by default, or probability in %) and the dominant wind direction. The temperature values can be colored by temperature.

• Day Detail View: Tap a day in the overview, or anywhere in one of the meteograms, to open the detail of that day: 4, 6 or 8 columns of 6, 4 or 3 hours (default 8 columns of 3 hours, set in the settings). Each column shows the weather icon, the average temperature, the average humidity (optional), the rain (total amount in mm/inch, or average probability in %) and the wind compass with the Beaufort force of the average wind. Below it the meteograms use the same column division, with one bar per hour (24 per day) and every hour on the time axis. Swipe left/right (or use the arrow keys) to go to the previous or next day (day 1 to 14). Return to the 14-day view with a short tap anywhere on the day view (except the top bar), with the back arrow in the top bar (the hamburger icon animates into an arrow), with the Chrome back button or with the Android back button.

• Smart Weather Icons: Day icons that show how much of the possible sunshine was blocked by clouds (sunrise and sunset are taken into account), 1, 2 or 3 drops/flakes for slight, moderate or heavy precipitation, and a top bar icon that shows the current weather (with a moon at night). In the day view every column gets the same sunshine-aware icon; a column that contains sunrise or sunset shows the daytime icon, the moon is only used when the whole column is dark.

• Wind Compass: Compass symbol with an arrow pointing to where the wind blows and the wind force (Beaufort) in the center. Optionally the dial takes the color of the wind speed, like the bars in the wind panel.

• Current Temperature: The top bar shows the current weather icon, the current temperature and the selected location.

• Hourly Meteograms: 24 individual bars per day, with a time axis showing 0, 6, 12 and 18 hours (every hour in the day view), and a Y-axis with units.

• Accurate Hourly Timing: Open-Meteo reports sunshine, precipitation and wind gusts for the hour that ends at the time stamp. MeteYo moves these values so every bar is drawn in the hour it belongs to.

• Hour Info Bubble: Long-press (touch) or hold the right mouse button on a meteogram: a small line points at the hour you touch and a bubble shows the hour and its value. Move left/right to change the hour, release to hide it. Normal swiping and scrolling keep working.

• Temperature Panel: The air temperature as bars and the apparent (feels-like) temperature as a thin line. The colors follow the temperature, from blue (cold) over green and yellow to orange and red (hot), also for negative temperatures. Optionally the bars are drawn as a color gradient that follows the temperature scale of the Y-axis.

• Precipitation Panel: Precipitation amount per hour as bars and the precipitation probability (%) as a line.

• Sunshine Panel: Sunshine duration in minutes per hour.

• Wind Panel: Wind speed bars with the wind gusts behind them (50% transparent). The bar color changes from green to orange to red above configurable thresholds.

• Cloud Cover Panel: (optional) Cloud cover per hour as grey bars on a blue sky background. The sky is only drawn between sunrise and sunset and is dimmed at sunrise and sunset. In the day view the sunrise and sunset hours get a red, orange and purple glow, which is muted by clouds, rain and fog (can be switched off in the settings).

• Optional Panels: Cloud Cover, Pressure, Relative Humidity, Apparent Temperature, UV Index and Snowfall, with color scales depending on the value. The Apparent Temperature panel follows the color gradient option of the Temperature panel. Choose which panels are visible, in any combination.

• Weather Models: Use Auto (best match) or select a specific weather model (ECMWF, GFS, ICON, Météo-France, UK Met Office, KNMI, DMI, MET Norway, MeteoSwiss, JMA, GEM, CMA) or enter a custom model id.

• Flexible Location: Use the device location, search a place by name or enter latitude/longitude manually.

• Favorite Locations: Places selected by name are remembered, select or delete them with one tap.

• Units: Wind speed (km/h, m/s, mph, knots), temperature (°C, °F) and precipitation (mm, inch). The overview can show the daily rain as an amount (mm/inch, default) or as a probability (%).

• Themes: Dark, light or system theme.

• Pull Down to Refresh: Pull down at the top of the page to reload the data. The data is also refreshed automatically every 30 minutes.

• Offline Cache: The last received forecast is kept and shown when there is no connection.

• Android Widget: A resizable home screen widget with the 7-day overview: current weather icon, temperature and location on top, and for each day the weather icon, minimum and maximum temperature (optionally colored by temperature), the average humidity (optional), rain (mm/inch by default, or %) and wind compass. It uses the location, units, weather model, theme, wind colors and display options of the app. Tap the widget to open the app and refresh the widget. The update interval (default 30 minutes, minimum 15) and the transparency (default 50%) are set in the settings.

• Interface available in English, French or Dutch

Version History
---------------

Version 1.01.01  (31/10/2026) first version

Version 1.11.01  (06/10/2026) first release

Version 1.14.02  (08/11/2026) Android widget, hour info bubble, bug fixes and new features

Version 1.15.16  (11/11/2026) day detail view, humidity, new temperature meteogram with colors and gradient, sky background with sunrise and sunset, correct hourly timing, rain in mm by default, new widget

Version 1.15.19  (17/11/2026) save device location or latitude/longitude as favorite

Version 1.16.02  (18/11/2026) selectable interface language: English/French/Dutch
 
Download and Installation
-------------------------

Make sure sideloading apps is enabled in Android: Go to Settings → Security (or Privacy) and enable Install unknown apps for your browser/file manager.
Download the MeteYo app package from https://bit.ly/meteyo.
Unzip the package and install the MeteYo.apk file to your Android device.

An internet connection is required to retrieve the forecast. Allow location access if you want MeteYo to use the position of your device, otherwise select a place by name in the settings.

Support
-------

For questions, comments and bugs, send an e-mail to xplorr@live.com.

License
-------

This software is provided free of charge. Weather data is provided by Open-Meteo.com (https://open-meteo.com) under the Creative Commons Attribution 4.0 International License (CC BY 4.0). The Open-Meteo API is free for non-commercial use. See their terms for details and for commercial use.

If you keep using this software, send me an appreciation or feedback e-mail for my programming effort and sharing this software. 
Or even better, buy me a coffee via PayPal: https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=B4XF8C2RNEMPN

Quick Start Guide
-----------------

• Swipe left/right on the panels to switch between days 1–7 and 8–14 (or tap one of the two dots).

• Tap a day in the overview, or anywhere in a meteogram, to open the detail view of that day. In the day view swipe left/right for the previous or next day. Tap anywhere on the day view (except the top bar), use the back arrow in the top bar or the Android back button to return to the 14-day view.

• Pull down at the top of the page to refresh the data.

• Tap on the current location in the top bar to select a favorite location.

• Long-press (touch) or right-click and hold (mouse) on a graph to see the value of that hour; move to change the hour.

• Tap the hamburger menu (top left) to open the menu with Settings and Info.

• Widget: long-press an empty spot on your Android home screen, choose Widgets, select MeteYo and stretch it to the size you like. Tap the widget to open the app and update the widget.

• Overview:       Day, date, weather icon, minimum (small, dimmed) and maximum temperature, humidity (optional), rain (amount or probability) and wind compass for each day. Tap a day to open the day view

• Day view:       Columns of 6, 4 or 3 hours with weather icon, average temperature, humidity, rain and wind compass, followed by the hourly meteograms. Swipe left/right for the previous or next day

• Temperature:    Hourly air temperature (bars) and apparent temperature (line), colored from blue = cold to red = hot

• Precipitation:  Hourly amount (bars) and probability (line)

• Sunshine:       Hourly sunshine duration in minutes

• Cloud Cover:    Hourly cloud cover (optional panel) on a sky background between sunrise and sunset

• Wind:           Hourly wind speed and gusts, green → orange → red

• Compass:        The arrow points to where the wind blows, the number is the wind force in Beaufort

• Icons:          1, 2 or 3 drops/flakes = slight, moderate or heavy. A larger cloud over the sun = less sunshine


Settings:

• Theme:          Dark, light or system theme

• Location:       Use device location, search a place by name, or enter latitude/longitude

• Timezone:       Auto (device timezone) or a specific timezone, for example Europe/Brussels

• Units:          Wind speed, temperature and precipitation, and whether the overview shows rain as mm/inch (amount, default) or as % (probability)

• Weather model:  Auto (best match) or a specific weather model

• Visible panels: Select which extra panels are shown (the overview is always visible)

• Show humidity:  Show the average humidity (icon and %) in the overview, the day view and the widget (default on)

• Color the temperature value: Color the temperature values in the overview, the day view and the widget by temperature (default on)

• Temperature bars as color gradient: Draw the bars of the Temperature and Apparent Temperature panels as a gradient that follows the temperature scale, instead of one color per bar (default on)

• Sunrise & sunset color gradient on sky: In the day view, show the red, orange and purple sunrise and sunset glow on the sky of the Cloud Cover panel. When off, or in the 14-day view, sunrise and sunset are a dimmed shade of blue (default on)

• Day view columns: 4 columns of 6 hours, 6 columns of 4 hours or 8 columns of 3 hours (default)

• Wind colors:    Wind speed (in the selected unit) where the bars start turning orange and red, and an option to show these colors in the overview dials

• Android widget: Update interval in minutes (default 30, minimum 15) and transparency in % (default 50, 0 = opaque, 100 = fully transparent)

Legal Disclaimer and Terms of Use
---------------------------------

By accessing or using MeteYo, you agree to the following terms and conditions:

• Warranty Disclaimer & Limitation of Liability
This software and the accompanying files are provided “as is”, without any express or implied warranties, including but not limited to warranties of merchantability, fitness for a particular purpose, and non-infringement. In no event shall the author be liable for any claims, damages, or other liabilities, whether direct, indirect, incidental, consequential, loss of business profits, or special damages, arising out of or in connection with the use or inability to use this software, whether under contract, tort, or otherwise.

• Forecast Accuracy Disclaimer
Weather forecasts are predictions and can be wrong. MeteYo shows the data as it is received from Open-Meteo and from the weather models you select. Do not rely on MeteYo for decisions involving safety, health, aviation, navigation, or protection of life and property. Always consult official weather warnings from your national weather service.

• Software Operation and Compatibility Disclaimer
The author cannot guarantee that the software will continue to operate in the future, for example in the event that the Open-Meteo API is changed, restricted or discontinued in a manner that prevents the author from maintaining compatibility between the software and the service, or for any other unforeseen reason.

• Location and Privacy
If you allow it, MeteYo uses the location of your device to retrieve the forecast. The coordinates are sent to Open-Meteo to receive the forecast, and place names you search are sent to the Open-Meteo geocoding service. Your settings and favorite locations are stored locally on your device.

• Intellectual Property Compliance
The author of MeteYo is committed to respecting and protecting intellectual property rights, including copyrights, and intends to comply with all applicable laws and regulations in this regard.

• Attribution of Data
Weather data by Open-Meteo.com (https://open-meteo.com), licensed under CC BY 4.0. Underlying data is provided by national weather services and weather models, such as ECMWF, NOAA, DWD, Météo-France, UK Met Office, KNMI, DMI, MET Norway, MeteoSwiss, JMA, Environment Canada and CMA.
