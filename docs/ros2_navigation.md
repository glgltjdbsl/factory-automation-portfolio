# ROS2 기반 모바일 로봇 자율주행 실습

**실습 환경** · Ubuntu · ROS2 Jazzy · Gazebo · RViz2

## 1. 로봇 모델링과 주행 환경 구성

URDF/Xacro로 차체와 바퀴, 센서의 연결 구조를 정의했습니다. Gazebo에서 장애물이 있는 공간에 로봇을 배치하고 키보드로 조작해 주행을 확인했습니다.

<table>
<tr><th width="50%">RViz 로봇 모델</th><th width="50%">Gazebo 주행 환경</th></tr>
<tr>
<td><img src="../portfolio_assets/images/01_urdf_model.jpg" alt="URDF로 구성한 모바일 로봇" width="390"></td>
<td><img src="../portfolio_assets/images/04_gazebo_robot.jpg" alt="장애물이 있는 가상 공간에 배치한 로봇" width="390"></td>
</tr>
</table>

[URDF 모델](../robot_sim_ws/src/my_robot_description/urdf/my_robot.urdf.xacro) · [TF 트리](../portfolio_assets/images/05_tf_tree.jpg) · [키보드 주행 영상 다운로드](https://github.com/glgltjdbsl/factory-automation-portfolio/raw/refs/heads/main/portfolio_assets/videos/01_teleoperation.mp4)

## 2. 센서 연동과 데이터 확인

ROS-Gazebo 브리지로 주행 명령(`/cmd_vel`), 오도메트리(`/odom`), 좌표 변환(`/tf`)과 센서 데이터를 연동했습니다. RViz에서 좌표계 연결 상태와 주행 중 수신한 LiDAR 스캔, 카메라 영상을 확인했습니다.

<table>
<tr><th width="50%">LiDAR 스캔 · <code>/scan</code></th><th width="50%">카메라 영상 · <code>/camera/image</code></th></tr>
<tr>
<td><img src="../portfolio_assets/images/06_lidar_rviz.jpg" alt="RViz에 표시된 LiDAR 스캔 데이터" width="390"></td>
<td><img src="../portfolio_assets/images/07_camera_rviz.jpg" alt="RViz에서 확인한 로봇의 카메라 영상" width="390"></td>
</tr>
</table>

[브리지 설정](../robot_sim_ws/src/my_robot_gazebo/params/my_robot_bridge.yaml) · [LiDAR 연동 영상 다운로드](https://github.com/glgltjdbsl/factory-automation-portfolio/raw/refs/heads/main/portfolio_assets/videos/02_lidar_teleop.mp4) · [카메라 연동 영상 다운로드](https://github.com/glgltjdbsl/factory-automation-portfolio/raw/refs/heads/main/portfolio_assets/videos/03_camera_teleop.mp4)

## 3. SLAM 지도 생성과 저장

LiDAR 스캔과 오도메트리 데이터를 바탕으로 `slam_toolbox`에서 지도를 생성했습니다. RViz에서 지도를 확인한 뒤 이미지와 설정 정보를 각각 PGM과 YAML 파일로 저장했습니다.

<table>
<tr><th width="50%">RViz 지도 생성 과정</th><th width="50%">저장한 지도</th></tr>
<tr>
<td><img src="../portfolio_assets/images/08_slam_rviz.jpg" alt="LiDAR 스캔을 바탕으로 생성 중인 지도" width="390"></td>
<td><img src="../portfolio_assets/images/09_slam_map.jpg" alt="주행 환경의 지도를 저장한 결과" width="390"></td>
</tr>
</table>

[SLAM 실행 파일](../robot_sim_ws/src/my_robot_slam/launch/mapping.launch.py) · [SLAM 설정](../robot_sim_ws/src/my_robot_slam/params/slam_toolbox.yaml) · [지도 이미지(PGM)](../robot_sim_ws/maps/my_map.pgm) · [지도 설정(YAML)](../robot_sim_ws/maps/my_map.yaml)

## 4. Nav2 경로 계획과 주행

저장한 지도에서 AMCL로 로봇의 위치를 추정하고 LiDAR로 감지한 장애물을 비용 지도(Costmap)에 반영했습니다. NavFn으로 목표 지점까지의 경로를 계획하고 DWB로 경로를 따라가도록 설정했습니다.

<table>
<tr><th width="50%">RViz 경로와 로봇 위치</th><th width="50%">Gazebo 주행 화면</th></tr>
<tr>
<td><img src="../portfolio_assets/images/10_navigation_rviz.jpg" alt="RViz에 표시된 계획 경로와 비용 지도" width="390"></td>
<td><img src="../portfolio_assets/images/11_navigation_gazebo.jpg" alt="지도 기반으로 주행하는 가상 로봇" width="390"></td>
</tr>
</table>

[Nav2 주행 영상 다운로드](https://github.com/glgltjdbsl/factory-automation-portfolio/raw/refs/heads/main/portfolio_assets/videos/04_navigation_demo.mp4) · [Nav2 설정](../robot_sim_ws/src/my_robot_navigation/params/nav2_params.yaml) · [단일 목표 코드(NavigateToPose)](../robot_sim_ws/src/my_robot_controller/my_robot_controller/nav_to_pose.py) · [경유점 코드(FollowWaypoints)](../robot_sim_ws/src/my_robot_controller/my_robot_controller/waypoint_navigation.py)

RViz에서는 계획 경로를, Gazebo에서는 로봇의 주행 동작을 확인했습니다. 경유점 도착률과 장애물 회피 성공률은 따로 측정하지 않았습니다.
