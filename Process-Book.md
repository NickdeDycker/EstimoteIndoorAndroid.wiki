12/1/2015:
- Found and fixed a bug in the ListViewAdapter.
- Beacons now show on the map with a radius equal to the distance to the phone.
- Cleared up code.

13/1/2015:
- Searched for a way to improve accuracy.
- Searched for Bluetooth settings for better readings. 
- Cleared up code.

14/1/2015:
- Implemented more readings per second from the beacon (10 times as much)
- Started writing out a user location algorithm.

15/1/2015:
- Changed Layout

16-17/1/2015:
- Tried to find position with intersecting circles, but no better results.
- Read up on how to define the distance myself, rather than using the SDK.

18/1/2015:
- Tried to view/change beacon power in app.

19-23/1/2015:
- Added z-axis (hard-coded still because eclipse crashes)
- The beacons are now sorted on their minor
- Added two different ways of measuring distance
- Rewrote some code
- Added a reset button to start fresh
- Changed the way the user and beacons show up on the map

24-28/1/2015:
- Added activity to change x, y, z and the minor, power and interval settings.
- Added a small info button to see what every aspect of a beacon means.
- Refactored the code
- Names/comments/headers/indentation fixed etc.
- Changed to single measurement to a tablelayout.
- Changed the algorithm a small bit in case of special cases.
- Added a timer before a user position shows.