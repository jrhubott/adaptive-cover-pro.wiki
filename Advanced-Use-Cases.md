## Advanced Use Cases

Recipes for wiring Adaptive Cover Pro to other Home Assistant entities and automations. Each page covers one pattern in full, using the [Runtime Configuration Services](Runtime-Configuration-Services) to change settings at runtime without opening the Options UI.

---

- [Dynamic Temperature Thresholds](Advanced-Use-Cases-Dynamic-Temperature-Thresholds): adjust `temp_low`, `temp_high`, and `outside_threshold` from dashboard sliders
- [Dynamic Tracking Window](Advanced-Use-Cases-Dynamic-Tracking-Window): drive the start and end of the tracking window from `input_datetime` helpers
- [Bedroom Sleep Mode](Advanced-Use-Cases-Bedroom-Sleep-Mode): keep blinds closed from bedtime until just before your alarm, overriding sunrise
- [Handling Variable Cloud Cover](Advanced-Use-Cases-Cloudy-Days): reduce yo-yo behavior when lux sensors react to passing clouds
- [Indoor Lux Sensor Behind the Cover](Advanced-Use-Cases-Coupled-Indoor-Lux): use a lux sensor that the cover itself shades, via an asymmetric latch that ignores the cover's own shadow
- [Venetian Tilt-Only on Overcast Days](Advanced-Use-Cases-Venetian-Tilt-Only): open the slats fully when cloudy while solar tracking keeps positioning the blind
- [Forecast-Based Shading](Advanced-Use-Cases-Forecast-Based-Shading): shade on days that *will* be hot, driven by the forecast maximum instead of the live outdoor temperature
- [Custom Position Only When Sun Is in FOV](Advanced-Use-Cases-Sun-In-FOV-Custom-Position): gate a custom-position slot on the sun being in the window's sun acceptance angle, using the built-in Sun Infront sensor
- [Suppress Closing While a Door Is Open](Advanced-Use-Cases-Door-Open-Lockout-Suppression): hold a terrace/balcony blind fully open while the door contact is open, so it can't close over an open door (anti-lockout)
- [Keep a Blind Clear of the Sill](Advanced-Use-Cases-Window-Open-Position-Floor): floor the position so a blind inside the window reveal can't be pulled against the frame by a draft, while sun tracking keeps working above the floor
