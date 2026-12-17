# NP-CADR system architecture

**English** · [한국어](ARCHITECTURE.ko.md) · [Overview](README.md)

## 1. One delivery from start to finish

![The robot delivers camping gear, pauses for a pedestrian and returns to charge.](https://github.com/user-attachments/assets/5e8f7460-8d21-4851-be43-b61c4cc8b00f)

NP-CADR carries camping gear from a drop-off point to a campsite. The guest chooses a site and requests the return trip after unloading. The robot returns to the drop-off point, parks, and docks if it needs a charge.

## 2. How a request reaches the wheels

![Motion requests and obstacle information reach a safety gate that can stop the robot.](https://github.com/user-attachments/assets/b4fbdf9e-bec0-4b4c-ba94-ca860ac59d1d)

When a pedestrian steps onto the road, the delivery status still reads **Heading to campsite**, but the wheels stop. The mission manager tracks what the robot is trying to do. The safety gate decides whether it can move at that instant.

| Situation | Motion request | What reaches the wheels |
| --- | --- | --- |
| Driving along a clear road | The robot follows the route to the campsite. | The safety gate passes a speed-limited command to the platform. |
| A pedestrian blocks the route | The path follower may continue requesting motion. | The gate commands zero speed. The robot checks that the path is clear before resuming slowly. |
| Entering a campsite | The robot switches from road travel to a sideways approach. | The platform aligns the wheels for a sideways move. The same obstacle checks still apply. |
| Returning to the drop-off point | The parking controller lines up the robot and reverses. | If charging is required, the robot lines up with the charger. |

## 3. Where the robot is and which way it faces

![Position and heading estimates adapt as satellite reception changes.](https://github.com/user-attachments/assets/2ef53311-8665-46cd-b901-bf0f6f58f3f9)

The robot checks position and heading separately. When a measurement fails its quality check, the filter can still use other valid observations.

## 4. Steering in a narrow campsite

![Four-wheel steering for road travel, sideways motion and a turn in place.](https://github.com/user-attachments/assets/90c4ab4d-c9f3-45a6-bb32-8f2899fd625c)

The front and rear wheels steer in opposite directions on a curve and point the same way for a sideways move. To turn in place, each wheel aligns with the circle it traces around the center of the robot. When the robot switches between road travel and sideways travel, it stops and waits for the wheels to align. This keeps the chassis from drifting diagonally.

## 5. Site entry, return and charging

![An illustrative route shows site entry, unloading, the return trip and reverse parking.](https://github.com/user-attachments/assets/462cd626-5f91-426a-89cc-27077ffc3c96)

The robot pulls alongside the campsite, moves sideways into it, and turns to face the return direction. Once the guest unloads the gear and requests the return trip, the robot moves sideways back onto the road. The maneuver depends on the site layout. Some roadside sites use a separate turnaround area.

At the drop-off point, the robot parks in reverse. If charging is required, the robot docks and checks that charging has started.

## 6. Module responsibilities

| Module | Outputs |
| --- | --- |
| User interface and mission planning | Mission stage and current goal |
| Maps and localization | Road geometry, robot position and heading |
| Sensing and perception | Detected objects, obstacle information and charger marker |
| Route planning | Route and road-following commands |
| Maneuver control | Sideways motion, turns, parking and docking commands |
| Safety gate and health monitoring | Authorized motion or a stop command |
| Drive platform | Wheel steering, drive feedback and battery status |

[Back to overview](README.md)
