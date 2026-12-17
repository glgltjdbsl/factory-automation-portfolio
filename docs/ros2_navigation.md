# ROS2 기반 모바일 로봇 시뮬레이션

## 실습 구성

Ubuntu / ROS2 Jazzy · Gazebo · RViz2 · URDF/Xacro · slam_toolbox · Navigation2

## 모델링·센서 연동

- URDF/Xacro 기반 차체, 바퀴, 센서 링크 및 관절 정의
- Gazebo 장애물 환경 내 로봇 배치 및 키보드 주행 확인
- ROS-Gazebo 브리지 기반 `/scan`, `/odom`, `/cmd_vel`, `/tf`, 카메라 토픽 연동
- RViz 기반 TF 연결, LiDAR 스캔 및 카메라 데이터 확인

![TF tree](../portfolio_assets/images/05_tf_tree.jpg)

[URDF 모델](../robot_sim_ws/src/my_robot_description/urdf/my_robot.urdf.xacro) · [브리지 설정](../robot_sim_ws/src/my_robot_gazebo/params/my_robot_bridge.yaml) · [키보드 주행 영상](../portfolio_assets/videos/01_teleoperation.mp4)

## SLAM 지도 생성

LiDAR·Odometry 데이터를 활용한 `slam_toolbox` 기반 지도 생성 및 PGM/YAML 저장

![SLAM mapping](../portfolio_assets/images/08_slam_rviz.jpg)

![Saved map](../portfolio_assets/images/09_slam_map.jpg)

[SLAM 실행 파일](../robot_sim_ws/src/my_robot_slam/launch/mapping.launch.py) · [설정 파일](../robot_sim_ws/src/my_robot_slam/params/slam_toolbox.yaml) · [저장 지도](../robot_sim_ws/maps/)

## Nav2 지도 기반 주행

저장 지도 기반 위치 추정, 경로 표시 및 Gazebo 주행 확인

- 위치 추정: AMCL
- 경로 계획 및 추종: NavFn · DWB
- 장애물 정보 반영: LiDAR 기반 Costmap
- 목표 및 경유점 설정: NavigateToPose · FollowWaypoints

![Nav2 RViz](../portfolio_assets/images/10_navigation_rviz.jpg)

[Nav2 주행 영상](../portfolio_assets/videos/04_navigation_demo.mp4) · [Navigation 설정](../robot_sim_ws/src/my_robot_navigation/params/nav2_params.yaml) · [단일 목표 코드](../robot_sim_ws/src/my_robot_controller/my_robot_controller/nav_to_pose.py) · [경유점 코드](../robot_sim_ws/src/my_robot_controller/my_robot_controller/waypoint_navigation.py)
