Variablen (wahr/falsch || true/false) können als Schalter / Switch in HomeKit angezeigt werden.

`"variables":["Anwesenheit", "Sonne Hausseite A", "Sonne Hausseite B", "Sonne Hausseite C", "Sonne Hausseite D"],`

Jedoch wird der Status dieser Variablen  nicht automatisch aktualisiert! Das Problem ist, das die CCU keine Events sendet, wenn sich eine Variable ändert, aber da gibt es eine Lösung über eine virtuelle Taste.

Der Name der virtuelle Taste (aus dem WebIF) muss in der `config.json` unter `variable_update_trigger_channel` eingetragen werden. ("Homebridge Trigger" oder vor der Änderung des Namens "HM-RCV-50 BidCoS-RF:50")

![](https://user-images.githubusercontent.com/264264/42757786-87047576-8901-11e8-86bc-f9cf7d4557d5.png)

`"variable_update_trigger_channel":"Homebridge Trigger",`

Immer wenn sich eine Variable ändert muss die CCU diese Taste "drücken" (zb durch ein Programm). Immer wenn jetzt dieses virtuelle Tasten Event ausgelöst wird, lädt das Homebridge-Homematic Plugin alle Variablenwerte neu aus der CCU. 👍 