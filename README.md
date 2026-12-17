# Factory Automation Portfolio

**이송 로봇 제작 및 ROS2 기반 모바일 로봇 실습**

기계공학 프로젝트와 산업용 로봇 교육을 통해 수행한 장비 제어, 센서 연동, 지도 기반 주행 검증 자료를 정리했습니다. 생산설비의 안정적인 동작과 물류 자동화에 필요한 기계·제어·운용 역량에 초점을 맞췄습니다.

## 프로젝트 요약

| 프로젝트 | 수행 내용 | 확인한 결과 |
|---|---|---|
| [경사지 수평유지 이송 로봇](docs/mobile_robot_control.md) | 엔코더 기반 모터 회전량 보정, IMU 기반 액추에이터 제어, 구조해석 및 부품 경량화 | 직진 주행 보정 및 상판 제어 안정화 |
| [ROS2 기반 SLAM](docs/ros2_navigation.md#slam-지도-생성) | URDF/Xacro, Gazebo, LiDAR·Odometry 연동, slam_toolbox 실습 | 지도 생성·저장 및 센서 데이터 확인 |
| [Nav2 기반 주행](docs/ros2_navigation.md#nav2-지도-기반-주행) | 저장 지도 로딩, 위치 추정, Costmap·경로 확인, 목표 및 경유점 Action Client | RViz 경로 표시와 Gazebo 주행 동작 확인 |

## 결과물

<table>
<tr>
<td width="50%"><strong>SLAM 지도 생성</strong><br><img src="portfolio_assets/images/08_slam_rviz.jpg" alt="RViz SLAM mapping"><br><a href="robot_sim_ws/maps/my_map.yaml">저장 지도 YAML</a> · <a href="robot_sim_ws/maps/my_map.pgm">PGM 파일</a></td>
<td width="50%"><strong>Nav2 경로 계획</strong><br><img src="portfolio_assets/images/10_navigation_rviz.jpg" alt="RViz Nav2 path and costmap"><br><a href="portfolio_assets/videos/04_navigation_demo.mp4">주행 영상</a> · <a href="robot_sim_ws/src/my_robot_navigation/">Navigation 구성</a></td>
</tr>
<tr>
<td><strong>LiDAR 데이터 연동</strong><br><img src="portfolio_assets/images/06_lidar_rviz.jpg" alt="RViz LiDAR observation"><br><a href="portfolio_assets/videos/02_lidar_teleop.mp4">센서 확인 영상</a></td>
<td><strong>Gazebo 장애물 환경</strong><br><img src="portfolio_assets/images/03_gazebo_environment.jpg" alt="Gazebo obstacle environment"><br><a href="robot_sim_ws/src/my_robot_gazebo/">환경 및 ROS-Gazebo 연동</a></td>
</tr>
</table>

## 소스 코드

| 구성 | 역할 |
|---|---|
| [my_robot_description](robot_sim_ws/src/my_robot_description/) | URDF/Xacro, 로봇 모델, TF |
| [my_robot_gazebo](robot_sim_ws/src/my_robot_gazebo/) | 가상 장애물 환경, 로봇 스폰, ROS-Gazebo 브리지 |
| [my_robot_slam](robot_sim_ws/src/my_robot_slam/) | LiDAR 기반 SLAM 실행 및 설정 |
| [my_robot_navigation](robot_sim_ws/src/my_robot_navigation/) | AMCL, Nav2, Costmap, 계획·제어 노드 |
| [my_robot_controller](robot_sim_ws/src/my_robot_controller/) | NavigateToPose 및 FollowWaypoints Action Client |
| [maps](robot_sim_ws/maps/) | 실제 교육 실습에서 저장한 지도 |
| [portfolio_assets](portfolio_assets/) | 실습 화면 및 영상 |

[실행 및 점검 순서](docs/ros2_navigation.md) · [증빙 및 검증 범위](docs/verification.md)

## 수행 범위

- 이송 로봇은 4인 종합설계 프로젝트이며, 주행 및 상판 제어와 상판 구조해석 등에 참여했습니다. 자율주행 경로 계획·회피 기능은 해당 시제품에 구현하지 않았습니다.
- ROS2 자료는 120시간 로봇 직무교육에서 교안 기반으로 구성하고 실행을 점검한 시뮬레이션 실습입니다. SLAM 및 Nav2 알고리즘 전체를 독자 개발했다는 의미는 아닙니다.
- 저장 지도, RViz 캡처 및 주행 영상으로 확인한 범위와 향후 검증할 범위를 구분했습니다. 목표 도달 성공률·회피 성능·실제 공장 생산성은 측정하지 않았습니다.
- 기존 공개 [교육 실습 저장소](https://github.com/glgltjdbsl/sy)에서 모바일 로봇 관련 자료를 선별했습니다. 실습의 기술적 내용은 보존하고, 제출용 문서와 최소한의 패키지 메타데이터 정리를 추가했습니다.
