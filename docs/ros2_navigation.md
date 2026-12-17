# ROS2 기반 모바일 로봇 시뮬레이션

## 실습 구성

Ubuntu / ROS2 Jazzy · Gazebo · RViz2 · URDF/Xacro · slam_toolbox · Navigation2

로봇 모델 구성, 센서 연동, SLAM 지도 생성 및 Nav2 기반 주행 실습

## 모델링·센서 연동

- URDF/Xacro 기반 차체, 바퀴, 센서 링크 및 관절 정의
- Gazebo 장애물 환경 내 로봇 배치 및 키보드 주행 확인
- ROS-Gazebo 브리지 기반 `/scan`, `/odom`, `/cmd_vel`, `/tf`, 카메라 토픽 연동
- RViz 기반 TF 연결, LiDAR 스캔 및 카메라 데이터 확인

![TF tree](../portfolio_assets/images/05_tf_tree.jpg)

[URDF 모델](../robot_sim_ws/src/my_robot_description/urdf/my_robot.urdf.xacro) · [브리지 설정](../robot_sim_ws/src/my_robot_gazebo/params/my_robot_bridge.yaml) · [키보드 주행 영상](../portfolio_assets/videos/01_teleoperation.mp4)

## SLAM 지도 생성

`slam_toolbox` 기반 LiDAR·Odometry 데이터 활용, 장애물 환경 지도 생성 및 PGM/YAML 형식 저장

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

저장 지도 로딩, AMCL 기반 위치 추정, 전역·지역 Costmap 및 목표 지점 경로 표시, Gazebo 주행 확인

- 지도 및 LiDAR 기반 위치 추정: AMCL
- 전역 경로 계획: NavFn
- 지역 경로 추종: DWB
- 장애물 정보: LiDAR 기반 obstacle layer와 inflation layer
- 단일 목표: NavigateToPose
- 복수 경유점: FollowWaypoints

![Nav2 RViz](../portfolio_assets/images/10_navigation_rviz.jpg)

[Nav2 주행 영상](../portfolio_assets/videos/04_navigation_demo.mp4) · [Navigation 설정](../robot_sim_ws/src/my_robot_navigation/params/nav2_params.yaml) · [단일 목표 코드](../robot_sim_ws/src/my_robot_controller/my_robot_controller/nav_to_pose.py) · [경유점 코드](../robot_sim_ws/src/my_robot_controller/my_robot_controller/waypoint_navigation.py)

**확인 결과:** 저장 지도 로딩, 경로 표시 및 Gazebo 주행 동작

## 실행 순서

| 단계 | 주요 실행 파일 |
|---|---|
| 로봇 시뮬레이션 및 센서 연동 | [gazebo.launch.py](../robot_sim_ws/src/my_robot_gazebo/launch/gazebo.launch.py) |
| SLAM 지도 생성 | [mapping.launch.py](../robot_sim_ws/src/my_robot_slam/launch/mapping.launch.py) |
| 지도 기반 Navigation | [navigation.launch.py](../robot_sim_ws/src/my_robot_navigation/launch/navigation.launch.py) |
| 목표 지점 및 경유점 설정 | [nav_to_pose.py](../robot_sim_ws/src/my_robot_controller/my_robot_controller/nav_to_pose.py) · [waypoint_navigation.py](../robot_sim_ws/src/my_robot_controller/my_robot_controller/waypoint_navigation.py) |
