Es gibt die Möglichkeit Schaltaktoren (welche in der Realität dann das Magnetventil eines Sprinklers im Garten steuern) auch als solche in Home einzubauen.

So ein Sprinkler in Home hat eine vorgegebene Zeit, die er läuft. Diese wird in den Details eingestellt.

Um einen Schaltaktor als Sprinkler zu definieren gibt es in der config.json einen Schlüssel:

```
"valves":["BidCos-RF.ABC1234567:1"]
```

Ähnlich wie bei Outlets verhalten sich die Kanäle in valves in dem Falle wie ein Home Sprinkler.

Die "Ein" Zeit wird beim Start als ON_Time an den Aktor gesendet, dieser geht dann nach der vorgegebenen Zeit aus.