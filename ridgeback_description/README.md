# Ridgeback Description
In order to faciliate editing structures, payloads, and edit other features on the Ridgeback, we use the following environment variables.

## RViz visualization

Visualize the base robot with movable-joint sliders:

```bash
roslaunch ridgeback_description view_robot.launch
```

Use `urdf_extras` to select any manipulation xacro that attaches to the
Ridgeback model. For example, to visualize the dual Panda variant:

```bash
roslaunch ridgeback_description view_robot.launch \
  urdf_extras:=$(rospack find ridgeback_franka_description)/urdf/ridgeback_dual_panda_description.urdf.xacro
```

The same argument works with xacros from `ridgeback_kinova_description`,
`ridgeback_iiwa_description`, and `ridgeback_ur_description`, provided their
vendor description packages are installed. Set `use_gui:=false` for the
non-GUI joint state publisher or `use_rviz:=false` to publish state without
starting RViz.

## Lasers
Select one front and one rear laser.
#### Front Hokuyo Laser
```bash
export RIDGEBACK_FRONT_HOKUYO_LASER=1
```
#### Rear Hokuyo Laser
```bash
export RIDGEBACK_REAR_HOKUYO_LASER=1
```
#### Front Sick Laser
```bash
export RIDGEBACK_FRONT_SICK_LASER=1
```
#### Rear Sick Laser
```bash
export RIDGEBACK_REAR_SICK_LASER=1
```
#### Front S300 Laser
```bash
export RIDGEBACK_FRONT_S300_LASER=1
```
#### Rear S300 Laser
```bash
export RIDGEBACK_REAR_S300_LASER=1
```

## Microstrain GX3, GX5, GX25
```bash
export RIDGEBACK_IMU_MICROSTRAIN=1
export RIDGEBACK_IMU_MICROSTRAIN_LINK="microstrain_link"
export RIDGEBACK_IMU_MICROSTRAIN_PARENT="base_link"
export RIDGEBACK_IMU_MICROSTRAIN_OFFSET="-0.139 0.096 0.100"
export RIDGEBACK_IMU_MICROSTRAIN_RPY="3.14159 0 -1.5707"
```

## Microstrain  GX2 Legacy
```bash
export RIDGEBACK_MICROSTRAIN_IMU=1
export RIDGEBACK_MICROSTRAIN_IMU_PREFIX="upgraded"
export RIDGEBACK_MICROSTRAIN_IMU_MOUNT="mid"
export RIDGEBACK_MICROSTRAIN_IMU_OFFSET="0 0 0"
export RIDGEBACK_MICROSTRAIN_IMU_RPY="0 0 0"
```
