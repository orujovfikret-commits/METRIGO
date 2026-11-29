# METRIGO — Step 0: Robot Kit Validation

**Date:** 2026-11-29

## Work Completed

- Assembled the ELEGOO Conqueror robot using the official manual.
- Photographed the assembly process and documented the purchased parts.
- Tested all built-in modes: remote control, line tracking, obstacle avoidance and phone control.
- Uploaded the official ELEGOO firmware successfully from the laptop.
- Initially observed unwanted movement drift. Identified the suspension assembly as the cause and corrected it.
- Tested the robot's straight-line movement and turning behaviour.

## Speed Test

**Method:** Drove the robot straight for 5 seconds and measured the distance travelled. Repeated three times.

| Trial | Time | Distance | Speed |
|---|---:|---:|---:|
| 1 | 5 s | ~200 cm | ~40.0 cm/s |
| 2 | 5 s | 206 cm | 41.2 cm/s |
| 3 | 5 s | 187 cm | 37.4 cm/s |

Average speed:

(40.0 + 41.2 + 37.4) / 3 = 39.53 cm/s

**Result:** Approximately 39.5 cm/s (0.395 m/s).

Note: The first distance was estimated.

## Turning Accuracy Test

**Method:** Manually commanded 90-degree turns using the remote control.

**Observations:**
- The robot consistently appeared to turn approximately 90 degrees.
- Visual estimates were around 89–91 degrees.
- No significant inconsistency was noticed.

**Result:** Manual turning appeared consistent at approximately 90 degrees.

Note: These were visual observations, not precise protractor measurements. Five individual numerical errors were not recorded.

## Problems and Fixes

The robot initially showed unwanted movement drift. The suspension assembly was identified as the cause. After correcting the assembly, the movement improved.

## Battery Test

**Status:** Not completed.

The battery runtime test is postponed. It still needs to be performed by fully charging the battery, driving the robot in a loop and recording the runtime until it stops.

## Remaining Work

- Complete the battery runtime test.

## Conclusion

The robot was assembled, its built-in modes were tested, and the official firmware was uploaded successfully. The measured average speed was approximately 39.5 cm/s. Manual 90-degree turning appeared consistent. Battery runtime testing remains outstanding.