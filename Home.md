
***

#### Current development: Latent Flight-phase analysis and (eventually) flight command and control.


# **Vehicle Flight Phases**
_(Assuming two-stage)_
+ **Pad**
+ **Thrust 1**
---> Stage 1 fuel depleted
+ **Coast 1 Unseparated**
---> Stage separation
+ **Coast 1 Separated**
---> Stage 2 ignition
+ **Thrust 2**
---> Stage 2 fuel depleted
+ **Coast 2**
---> (potentially* vehicle apogee)
---> (Drogue parachute deploys)
+ **Drogue Parachute Deployed**
---> Main parachute deploys
+ **Main Parachute Deployed**
+ **Vehicle Landed**

\* Drogue chute can potentially deploy prior to apogee

_Note: There exists no guarantee that the vehicle executes any of these events successfully. Much of the design here will require consideration of that fact._

Excluding the transition events, which can be considered to be instantaneous transitions between the flight phases, we have:

+ **Pad**
+ **Thrust 1**
+ **Coast 1 Unseparated**
+ **Coast 1 Separated**
+ **Thrust 2**
+ **Coast 2**
+ **Drogue Deployed**
+ **Main Deployed**
+ **Landed**

## PAD
+ **Pad Altitude**
  + Periodically (say, every 200ms) set the pad altitude to the current sensed altitude _unless_ any of the following are true:
    + the vehicle is experiencing an acceleration higher than a _nominal, "at-rest" level_<sup>[1]</sup>. If so, _direct the next [few] checks_<sup>[2]</sup> to see if that high acceleration subsides without a _significant altitude delta_<sup>[3]</sup>.
    + the current altitude is beyond a _altitude delta_<sup>[4]</sup> from the stored pad altitude.

---

#### Pre-Flight (i.e., compile time) Constants:
+ <sup>[1]</sup>  **`kHigherThanNominalAccelerationThreshold`**:
`kHigherThanNominalAccelerationThreshold = kNominalAcceleration * kNominalAccelerationCoefficient` where `kNominalAccelerationCoefficient` is greater than 1.0 and probably less than 1.1 and where `kHigherThanNominalAccelerationThreshold` and `kNominalAcceleration `are given by the same units.
+ <sup>[3]</sup>  **`kLiftoffAltitudeDelta`**:
`kLiftoffAltitudeDelta` = 


<sup>[2]</sup>  Recall that we are currently restricted to a single thread. This restraint requires that none of these checks _lock_ the thread for very long. Specifically, we will **disallow** any thread _sleeping_ (i.e., `delay(...);` ). when we wish to continue checking for a condition. Instead, we still immediately release the thread back to the caller but set a flag (or flags) to direct the corresponding additional checks in the following update calls as needed.)