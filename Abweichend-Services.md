Seit https://github.com/thkl/homebridge-homematic/commit/4b5dca5f262db65488ca2af54f8270475e956c45 ist es möglich, über die config.json abweichende Services für einen spezifischen Kanal zu laden.
Beispiel: Ein Eingang eines HM-SCI-3-FM soll statt der normalen Contact Darstellung als LeakSensor benutzt werden.
In der config.json gib es eine services Rubrik. Einträge hier haben 2 Argumente: type und class. Um jetzt einem bestimmten Kanal eine Serviceklasse (und damit eine Darstellung in Homekit) zuzuweisen ist folgender Eintrag nötig:

```
{
  "type":"ChannelAdresse",
  "service":"Servicename"
}
```

Beispiel:
```
{
  "type":"JEQ012345678:1",
  "service":"HomeMaticHomeKitLeakSensorService"
}
```

Siehe auch https://github.com/thkl/homebridge-homematic/issues/524