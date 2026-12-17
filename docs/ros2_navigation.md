# ROS2 기반 모바일 로봇 시뮬레이션

## 실습 구성

Ubuntu / ROS2 Jazzy · Gazebo · RViz2 · URDF/Xacro · slam_toolbox · Navigation2

로봇 직무교육에서 수행한 모델 구성, 센서 연동, SLAM 지도 생성 및 Nav2 주행 실습입니다.

## 모델링·센서 연동

- URDF/Xacro에서 차체, 바퀴, 센서 링크 및 관절을 정의.
- Gazebo 가상 장애물 환경에 로봇을 배치하고 키보드 구동 동작 확인.
- ROS-Gazebo 브리지로 `/scan`, `/odom`, `/cmd_vel`, `/tf`, 카메라 토픽 연동.
- RViz에서 TF 연결, LiDAR 스캔과 카메라 데이터 확인.

![TF tree](../portfolio_assets/images/05_tf_tree.jpg)

[URDF 모델](../robot_sim_ws/src/my_robot_description/urdf/my_robot.urdf.xacro) · [브리지 설정](../robot_sim_ws/src/my_robot_gazebo/params/my_robot_bridge.yaml) · [키보드 주행 영상](../portfolio_assets/videos/01_teleoperation.mp4)

## SLAM 지도 생성

`slam_toolbox`를 통해 LiDAR 및 Odometry 기반의 장애물 환경 지도를 생성하고 PGM/YAML 형식으로 저장했습니다.

| 설정 | 값 |
|---|---|
| 지도 해상도 | 0.05 m/cell |
| 센서 토픽 | /scan |
| 좌표계 | map → odom → base_footprint |
| 모드 | mapping |

![SLAM mapping](../portfolio_assets/images/08_slam_rviz.jpg)

![Saved map](../portfolio_assets/images/09_slam_map.jpg)

[SLAM 실행 파일](../robot_sim_ws/src/my_robot_slam/launch/mapping.launch.py) · [설정 파일](../robot_sim_ws/src/my_robot_slam/params/slam_toolbox.yaml) · [저장 지도](../robot_sim_ws/maps/)

## Nav2 지도 기반 주행

저장된 지도를 불러온 뒤 AMCL 기반 위치 추정, 전역·지역 Costmap, 목표 지점에 대한 경로 표시 및 Gazebo 주행을 확인했습니다.

- 지도 및 LiDAR 기반 위치 추정: AMCL
- 전역 경로 계획: NavFn
- 지역 경로 추종: DWB
- 장애물 정보: LiDAR 기반 obstacle layer와 inflation layer
- 단일 목표: NavigateToPose
- 복수 경유점: FollowWaypoints

![Nav2 RViz](../portfolio_assets/images/10_navigation_rviz.jpg)

[Nav2 주행 영상](../portfolio_assets/videos/04_navigation_demo.mp4) · [Navigation 설정](../robot_sim_ws/src/my_robot_navigation/params/nav2_params.yaml) · [단일 목표 코드](../robot_sim_ws/src/my_robot_controller/my_robot_controller/nav_to_pose.py) · [경유점 코드](../robot_sim_ws/src/my_robot_controller/my_robot_controller/waypoint_navigation.py)

**확인 결과:** 저장 지도 로딩, 경로 표시, Gazebo 주행 동작.

## 실행 순서

**환경:** ROS2 Jazzy, ROS-Gazebo, Nav2, slam_toolbox, teleop_twist_keyboard.

### 1. 빌드

```bash
cd robot_sim_ws
source /opt/ros/jazzy/setup.bash
rosdep install --from-paths src --ignore-src -y
colcon build --symlink-install
source install/setup.bash
```

새 터미널에서도 ROS 환경과 워크스페이스를 source합니다.

### 2. Gazebo 및 센서 연동

```bash
ros2 launch my_robot_gazebo gazebo.launch.py
```

```bash
ros2 topic list
ros2 topic echo /scan --once
ros2 run tf2_ros tf2_echo odom base_footprint
```

### 3. SLAM 실습

서로 다른 터미널에서 실행합니다.

```bash
ros2 launch my_robot_slam mapping.launch.py
ros2 launch my_robot_slam mapping_rviz.launch.xml
ros2 run teleop_twist_keyboard teleop_twist_keyboard
```

생성된 지도를 새 이름으로 저장할 수 있습니다.

```bash
ros2 run nav2_map_server map_saver_cli -f "$PWD/maps/new_map"
```

### 4. 지도 기반 Navigation

SLAM 노드를 종료한 후 Gazebo를 유지한 상태에서 저장된 지도를 사용합니다.

```bash
ros2 launch my_robot_navigation navigation.launch.py map:="$PWD/maps/my_map.yaml"
ros2 launch my_robot_navigation navigation_rviz.launch.xml
```

RViz에서 위치 추정을 확인하고 초기 자세를 필요한 경우 설정한 뒤, 장애물과 지도 내 자유 공간을 확인하여 목표를 지정합니다.

```bash
ros2 action list
ros2 run my_robot_controller nav_to_pose --ros-args -p goal_x:=1.0 -p goal_y:=1.0 -p goal_yaw:=0.0 -p use_sim_time:=true
```

목표 좌표는 지도 내 자유 공간에 맞춰 지정합니다. 경유점은 `waypoint_navigation` 노드의 `waypoints` 파라미터로 전달합니다.
