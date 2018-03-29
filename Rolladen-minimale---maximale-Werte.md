Sollte es vorkommen, das Rollos in Homekit als geschlossen / geöffnet dargestellt werden sollen, auch wenn sie nicht ganz zu oder offen sind kann dies in der config.json eingestellt werden. Dies gilt dann für alle Rollos eines Aktortypen. Beispiel ist, das Rollo ist auf 20% (Belüftung) soll aber für HomeKit als geschlossen dargestellt werden.

```
"HmIP-BROLL:SHUTTER_VIRTUAL_RECEIVER": {
		"minValueForClose" : 20,
		"maxValueForOpen" : 80
}
```

minValueForClose = % Wert der, wenn er unterschritten wird als geschlossen gewertet werden soll
maxValueForOpen = % Wert der, wenn er überschritten wird als geöffnet gewertet werden soll

Beide Werte sind optional, wenn nichts angegeben ist, gilt minValueForClose  = 0 ; maxValueForOpen = 100