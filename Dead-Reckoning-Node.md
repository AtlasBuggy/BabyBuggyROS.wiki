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
test
sdk
fnsfa
sdaf
```

> wheel_vel = (right_vel + left_vel) / 2

> ang_vel = (right_vel - left_vel) / wheel_dist

Note that wheel_dist is the distance between the left and right encoders.