# 증빙 및 검증 범위

| 항목 | 확인 자료 | 판단 |
|---|---|---|
| 로봇 모델 및 TF | [RViz 모델](../portfolio_assets/images/01_urdf_model.jpg), [TF 트리](../portfolio_assets/images/05_tf_tree.jpg) | 교육 실습 기록 확보 |
| Gazebo 연동 및 수동 주행 | [Gazebo 화면](../portfolio_assets/images/04_gazebo_robot.jpg), [Teleoperation 영상](../portfolio_assets/videos/01_teleoperation.mp4) | 교육 실습 기록 확보 |
| 센서 데이터 | [LiDAR](../portfolio_assets/images/06_lidar_rviz.jpg), [Camera](../portfolio_assets/images/07_camera_rviz.jpg) | RViz 시각화 결과 확보 |
| SLAM 지도 | [RViz 지도](../portfolio_assets/images/08_slam_rviz.jpg), [PGM](../robot_sim_ws/maps/my_map.pgm), [YAML](../robot_sim_ws/maps/my_map.yaml) | 지도 파일 확보 |
| Nav2 | [RViz 경로](../portfolio_assets/images/10_navigation_rviz.jpg), [주행 영상](../portfolio_assets/videos/04_navigation_demo.mp4) | 경로 표시 및 로봇 이동 기록 확보 |
| 최종 도착·경유점 성공률 | Action Client 코드 | 정량적 성능 검증 자료 없음 |
| 실제 공장 적용 | 해당 없음 | 미수행 |

## 출처 및 범위

ROS2 소스와 증빙 파일은 기존 공개 저장소 [glgltjdbsl/sy](https://github.com/glgltjdbsl/sy)에서 모바일 로봇과 관련된 부분만 선별했습니다. 교육 예제를 독자 개발한 알고리즘으로 표현하지 않았습니다. 기존 소스의 라이선스 선언이 TODO인 패키지는 임의로 새로운 라이선스를 부여하지 않았습니다.

새 저장소에는 Python·Turtlesim·일반 OpenCV 기초 및 외부 ROS2 예제 저장소를 제외했습니다. 원본 기술 코드는 유지하고, 복제본의 패키지 메타데이터에 있던 연락처 이메일만 공개 범위를 줄이기 위해 익명화했습니다.

종합설계 및 실습의 실행 증빙을 구분했고, 저장소 정리 과정에서 Gazebo/ROS2 런타임 재실행은 하지 않았습니다.
