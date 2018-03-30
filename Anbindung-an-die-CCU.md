Das Homebridge Plugin kann an die RF, Wired und/order HmIP Schnittstelle angebunden werden. Dadurch werden alle Events von Geräten auf diesen Schnittstellen zum Plugin übertragen und in Echtzeit an HomeKit übertragen.

Die BidCos-RF Schnittstelle ist immer aktiv.
Wenn Wired oder HmIP Komponenten benutzt werden müssen die jeweiligen Schnittstellen in der config.json aktiviert werden:

Aktivierung der Wired Schnittstelle:
```
"enable_wired" : true
```

Aktivierung der HmIP Schnittstelle:
```
"enable_hmip" : true
```
