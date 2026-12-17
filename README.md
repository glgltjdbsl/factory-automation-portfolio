# Factory Automation Portfolio

이송 로봇 제작 및 ROS2 기반 자율주행 실습 포트폴리오

## 프로젝트

| 프로젝트 | 주요 기술 | 수행 내용 |
|---|---|---|
| [경사지 수평유지 이송 로봇](docs/mobile_robot_control.md) | STM32 · 엔코더 · IMU · PWM | 좌우 모터 회전량 보정, 상판 수평유지 제어 |
| [ROS2 기반 SLAM](docs/ros2_navigation.md#slam-지도-생성) | LiDAR · Odometry · slam_toolbox | 장애물 환경 지도 생성 및 저장 |
| [Nav2 기반 주행](docs/ros2_navigation.md#nav2-지도-기반-주행) | AMCL · Costmap · Nav2 | 지도 기반 위치 추정, 경로 표시 및 주행 |

**수행 구분:** 이송 로봇 종합설계(4인) / ROS2 모바일 로봇 실습(120시간 로봇 직무교육)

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

| 구성 | 설명 |
|---|---|
| [my_robot_description](robot_sim_ws/src/my_robot_description/) | 로봇 모델 및 TF |
| [my_robot_gazebo](robot_sim_ws/src/my_robot_gazebo/) | Gazebo 환경, ROS-Gazebo 브리지 |
| [my_robot_slam](robot_sim_ws/src/my_robot_slam/) | SLAM 실행 및 파라미터 |
| [my_robot_navigation](robot_sim_ws/src/my_robot_navigation/) | 위치 추정, 경로 계획 및 제어 |
| [my_robot_controller](robot_sim_ws/src/my_robot_controller/) | 단일 목표 및 경유점 Action Client |
| [maps](robot_sim_ws/maps/) | 저장 지도 |
| [portfolio_assets](portfolio_assets/) | 실습 사진 및 영상 |

[실행 방법](docs/ros2_navigation.md#실행-순서) · [실습 결과](docs/verification.md)
