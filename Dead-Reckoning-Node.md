# Dead Reckoning #

### To Run ###
Run `rosrun dead_reckoning dead_reckoning.py`

### Subscribed Topics ###
`/encoder1_raw`, `Int64`

`/encoder2_raw`, `Int64`

`/BNO055`, `Imu`

### Published Topics ###
`/odom`, `Odometry`

`/tf`, `TransformStamped`

### Details ###
This node takes in the wheel velocity and orientation from IMU to calculate a state estimate with the following simplified dead reckoning algorithm:

```
x = 0
y = 0
th = 0

r_prev = 0
l_prev = 0

loop:
   th <- /BNO055
   r_cur <- /encoder1_raw
   l_cur <- /encoder2_raw

   avg_diff = ((r_cur - r_prev) + (l_cur - l_prev))/2.0
   f_dist = avg_diff * TICKS_TO_M

   x += cos(th) * f_dist
   y += sin(th) * f_dist
```

Note that the actual file uses a rotation matrix to rotate f_dist to update the position in x, y, and z dimensions. 