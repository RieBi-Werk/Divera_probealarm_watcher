Diver_probealarm_watcher ist durch die Idee entstanden, Probealarme die entweder automatisch oder händisch ausgelöst werden automatisch zu schliessen nach in diesm Fall 5min.
Man kann die Zeit auch verändern, genau so wie das polling der API von Divera. aktuell wird alle 60 sekunden abgefragt. Auch diese Zeit kannst du verändern.
Ich habe die Datei aktuell auf einem PI 3 unter Pyhton3 laufen. Es funktioniert gut. Nach dem Schliessen der Probealarmierung mit bestimmten Keywords, die du auch verändern oder ergänzen kannst, wird der Alarm auch noch archviert.
Der nächste Schritt so ein Zeitstempel sein um jeden Alarm auch genau protokollieren zu können. 
