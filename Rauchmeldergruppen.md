Wenn IP Rauchmelder in einer Gruppe zusammengefasst sind, einer auslöst werden in Homekit alle als ausgelöst angezeigt. Das liegt daran, das die CCU den Zustand Alarm für jeden Melder setzt.

Ab https://github.com/thkl/homebridge-homematic/commit/c49434ac8c80105079d85b893464e819e19e5db1 kann das durch einen Parameter in der config.json verändert werden. Dann wird nur noch der Melder angezeigt, welcher ausgelöst hat.

Hinzugefügt werden muss:

```
"HmIP-SWSD:SMOKE_DETECTOR": {
  "single_alarm":true
}
```