# Dead Reckoning #

### To Run ###
Run `rosrun dead_reckoning dead_reckoning.py`

### Subscribed Topics ###
`/wheel_vel`, `Float64`

`/BNO055`, `Imu`

### Published Topics ###
`/dead_reckon_odom`, `Pose`

### Details ###
This node takes in the wheel velocity and orientation from IMU to calculate a state estimate with the following dead reckoning algorithm:

```
x = 0
y = 0
th = 0

loop:
   th <- /BNO055
   v <- /wheel_vel
   x = x + v*cos(th)*dt
   y = y + v*sin(th)*dt
```