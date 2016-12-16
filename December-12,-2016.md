##Console 6
Today we fixed up Ballchecking on our console. We found that the problem of getting stuck at certain locations was caused by this line:

    BCSketch.prototype.updateReadiness = function(amibNumber, readiness)
    {
      var amibIndex = amibNumber - 1; //this line was originally -2 which caused an index out of bounds error
      this.amibReadyArr[amibIndex] = readiness;
      ...
    }

It turns out that one of the amibReady events wasn't being called under certain conditions due to this index out of bounds error. We also added another location at the bottom gate of Golf. We found that the ball would get stuck in the golf game if the user didn't finish and therefore Ballchecking couldn't find it.

