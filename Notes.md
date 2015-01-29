- Not sure what this is used for - 

- Currently it supports no security for a beacon as it can't authenticated when it is registered in the Cloud (iOS?).
- The error is not taken on a correct way and it simply the biggest difference between calculated position and radius to the beacon.
- Some pictures might not actually show up well at the MapPosActivity since it's not optimized for pictures with a larger length than width.
- The way of measuring between positions might be ineffective. We have to restart the beaconManager between all the activities, I haven't found a way to change this. (Not closing the beaconManager might be a idea but at some point it will have to stop, which I can't define). 