# ferry-board

The Port Alder ferry desk publishes one small file, `status/health.json`, that the departures screen at the quay reads every few minutes. When it says `"status": "ok"` the screen shows the sailings. When it says anything else the screen goes blank.

Three weeks ago the file was left on `"down"` after a test and the screen stayed blank through the whole morning rush, because nobody was watching it. From now on a check should read the file on a schedule and whenever it changes, open an incident issue the moment it is not `ok`, and close that issue by itself once it is `ok` again, so the desk always knows.

Tested different situation to raise an issue `down`,  `degrade` 
