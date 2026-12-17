# Factory Automation Portfolio

이송 로봇 제작·제어 개선 및 ROS2 기반 자율주행 실습

## 1. 경사지 수평유지 이송 로봇

**종합설계 | 4인 팀 · 15주**

경사로 및 단차 환경에서 적재물의 수평을 유지하는 무한궤도 이송 로봇 제작

<img src="portfolio_assets/capstone/robot.jpg" alt="경사지 수평유지 이송 로봇 실물" width="780">

| 담당 업무 | 주요 성과 |
|---|---|
| 엔코더 기반 구동 모터 제어 | 좌우 회전량 편차 분석 및 PWM 피드백 보정 |
| IMU 기반 상판 수평유지 제어 | 센서 노이즈에 의한 액추에이터 반복 동작 감소 |
| 주행 시험 | 직진 주행 및 15° 이상 경사로 등판 확인 |

**주요 제어 기술:** STM32 · Encoder · PWM · IMU · UART · Raspberry Pi

[제어 로직 및 성능 검증 상세](docs/mobile_robot_control.md)

## 2. ROS2 기반 모바일 로봇 자율주행 실습

**로봇 직무교육(120시간) 중 모바일 로봇 시뮬레이션 실습**

| 수행 내용 | 주요 기술 |
|---|---|
| 로봇 모델링 및 센서 연동 | URDF/Xacro · Gazebo · LiDAR · TF · Odometry |
| SLAM 지도 생성 | slam_toolbox |
| 지도 기반 위치 추정·경로 계획 및 주행 | AMCL · Nav2 · Costmap |

<table>
<tr>
<td width="50%"><strong>SLAM 지도 생성</strong><br><img src="portfolio_assets/images/08_slam_rviz.jpg" alt="RViz SLAM mapping"><br><a href="robot_sim_ws/maps/">지도 파일</a></td>
<td width="50%"><strong>Nav2 경로 계획</strong><br><img src="portfolio_assets/images/10_navigation_rviz.jpg" alt="RViz Nav2 path and costmap"><br><a href="robot_sim_ws/src/my_robot_navigation/params/nav2_params.yaml">Nav2 설정 파일</a></td>
</tr>
</table>

### Nav2 주행 미리보기 · 4배속

<table>
<tr><th width="50%">Gazebo · 로봇 주행</th><th width="50%">RViz · 이동 경로와 로봇 위치</th></tr>
<tr><td colspan="2"><img src="portfolio_assets/images/nav2_navigation_preview.gif" alt="왼쪽은 Gazebo에서 주행하는 로봇, 오른쪽은 RViz에 표시된 경로와 로봇 위치" width="780"></td></tr>
</table>

[전체 주행 영상 다운로드 (MP4, 1분 4초)](https://github.com/glgltjdbsl/factory-automation-portfolio/raw/refs/heads/main/portfolio_assets/videos/04_navigation_demo.mp4)

- [ROS2 실습 과정](docs/ros2_navigation.md) · 로봇 모델링, 센서 연동, 지도 생성과 경로 계획
- [실습 결과 모음](docs/verification.md) · 단계별 화면, 주행 영상, 저장한 지도

### ROS2 소스 코드

- [로봇 모델 및 TF](robot_sim_ws/src/my_robot_description/)
- [시뮬레이션 환경 및 ROS-Gazebo 브리지](robot_sim_ws/src/my_robot_gazebo/)
- [SLAM](robot_sim_ws/src/my_robot_slam/)
- [Navigation](robot_sim_ws/src/my_robot_navigation/)
- [목표 지점 및 경유점 Action Client](robot_sim_ws/src/my_robot_controller/)
