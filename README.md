# Xue Duyang (薛度扬)

B.S. candidate in Computer Science and Technology  
College of Information Science and Technology  
Beijing University of Chemical Technology  

Research interests include robotics, computer vision, and multi-agent systems.

---

## 1. Multi-team Go2 cooperative carry

[unitree-go2-multi-team-cooperative-carry](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry)

Two Unitree Go2 teams carry a log through a 2 m door. A frozen low-level controller tracks bar commands at 50 Hz; a high-level MAPPO policy learns the door-crossing skill at 1 Hz. Built as an overlay on Isaac Lab 4.5 and HARL.

| Layer | Design |
|-------|--------|
| Low-level | Shared actor, 60-D observation, 12-D joint increments. Tracks bar speed, yaw, along-axis motion, and height. |
| High-level | One agent per team. Observation: 12-ray lidar, the other team, and geodesic distance to the door. |
| Training | Imitation warmup, shared or unshared actors, and ablations on sampling near the door. |

Code: [low-level](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/low_level_speed/README.md) · [`go2_multi_agent_speed.py`](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/low_level_speed/source/isaaclab_tasks/isaaclab_tasks/direct/go2_multi_agent/go2_multi_agent_speed.py) · [high-level](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/high_level_center_yard/README.md) · [`go2_cooperation_skill.py`](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/high_level_center_yard/source/isaaclab_tasks/isaaclab_tasks/direct/go2_multi_agent/go2_cooperation_skill.py) · [`go2_center_yard_obstacle_field.py`](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/high_level_center_yard/source/isaaclab_tasks/isaaclab_tasks/direct/go2_multi_agent/go2_center_yard_obstacle_field.py)

## 2. Map-free Go2-W auto-dock

[go2w-apriltag-autodock](https://github.com/ASUKA36/go2w-apriltag-autodock)

Go2-W enters a narrow charging bay from an AprilTag pose. Mid-360 lidar guides the final approach. Stages: pre-align, enter, crouch. The same controller runs in Gazebo and on the real robot. On hardware, docking succeeded in 29 of 30 trials.

Code: [`auto_dock.py`](https://github.com/ASUKA36/go2w-apriltag-autodock/blob/main/src/go2w_parking/scripts/auto_dock.py) · [planar plugin](https://github.com/ASUKA36/go2w-apriltag-autodock/blob/main/src/go2w_sim/src/go2w_planar_plugin.cpp) · [dynamics plugin](https://github.com/ASUKA36/go2w-apriltag-autodock/blob/main/src/go2w_sim/src/go2w_dynamics_plugin.cpp)

## 3. Museum knowledge system and Pocket Museum

[software-engineering-2303](https://github.com/ASUKA36/software-engineering-2303)

Course project on Chinese artifacts in overseas museums. I led the system: data model, knowledge graph, subsystem interfaces, and integration. I independently built Pocket Museum.

Code: [`image_search.py`](https://github.com/ASUKA36/software-engineering-2303/blob/main/mobile_museum_app/server/image_search.py) · [`build_image_index.py`](https://github.com/ASUKA36/software-engineering-2303/blob/main/mobile_museum_app/server/build_image_index.py)

## 4. Multi-layer steel bar intersection recognition

[steel-bar-intersection-recognition](https://github.com/ASUKA36/steel-bar-intersection-recognition)

Depth-based ground fitting and RGB–mask fusion isolate the top steel layer; YOLOv8n then detects unbound and bound intersections. On MuLSIR-252, test mAP50 is 98.8% and mAP50-95 is 78.5%. Published at CAC 2025.

Code: [`train.py`](https://github.com/ASUKA36/steel-bar-intersection-recognition/blob/main/train.py) · [`steel.yml`](https://github.com/ASUKA36/steel-bar-intersection-recognition/blob/main/steel.yml)

---

# 中文

计算机科学与技术本科在读  
信息科学与技术学院  
北京化工大学  

研究方向包括机器人、计算机视觉与多智能体系统。

## 1. 多队 Go2 协作抬杆过门

[unitree-go2-multi-team-cooperative-carry](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry)

两支 Unitree Go2 队伍抬杆穿过 2 m 门洞。低层 50 Hz 冻结跟踪杆指令，高层 MAPPO 以 1 Hz 学习过门技能。代码叠加在 Isaac Lab 4.5 与 HARL 上。

| 层级 | 设计 |
|------|------|
| 低层 | 共享 actor，60 维观测，12 维关节增量。跟踪杆速、偏航、轴向运动和高度。 |
| 高层 | 每队一个智能体。观测含 12 线激光、另一队特征，以及到门的测地距离。 |
| 训练 | 模仿热身，共享或非共享 actor，并对门区采样做消融。 |

代码：[低层](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/low_level_speed/README.md) · [`go2_multi_agent_speed.py`](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/low_level_speed/source/isaaclab_tasks/isaaclab_tasks/direct/go2_multi_agent/go2_multi_agent_speed.py) · [高层](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/high_level_center_yard/README.md) · [`go2_cooperation_skill.py`](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/high_level_center_yard/source/isaaclab_tasks/isaaclab_tasks/direct/go2_multi_agent/go2_cooperation_skill.py) · [`go2_center_yard_obstacle_field.py`](https://github.com/ASUKA36/unitree-go2-multi-team-cooperative-carry/blob/main/high_level_center_yard/source/isaaclab_tasks/isaaclab_tasks/direct/go2_multi_agent/go2_center_yard_obstacle_field.py)

## 2. Go2-W 无地图自动对接

[go2w-apriltag-autodock](https://github.com/ASUKA36/go2w-apriltag-autodock)

Go2-W 根据 AprilTag 位姿进入窄充电库，末段由 Mid-360 激光辅助。控制分预对准、进库、下蹲。同一控制器用于 Gazebo 和实机。实机 30 次对接成功 29 次。

代码：[`auto_dock.py`](https://github.com/ASUKA36/go2w-apriltag-autodock/blob/main/src/go2w_parking/scripts/auto_dock.py) · [平面插件](https://github.com/ASUKA36/go2w-apriltag-autodock/blob/main/src/go2w_sim/src/go2w_planar_plugin.cpp) · [动力学插件](https://github.com/ASUKA36/go2w-apriltag-autodock/blob/main/src/go2w_sim/src/go2w_dynamics_plugin.cpp)

## 3. 海外文物知识系统与掌上博物馆

[software-engineering-2303](https://github.com/ASUKA36/software-engineering-2303)

软件工程课程设计，面向海外馆藏中国文物。我担任总负责人，负责数据模型、知识图谱、子系统接口和联调，并独立开发掌上博物馆。

代码：[`image_search.py`](https://github.com/ASUKA36/software-engineering-2303/blob/main/mobile_museum_app/server/image_search.py) · [`build_image_index.py`](https://github.com/ASUKA36/software-engineering-2303/blob/main/mobile_museum_app/server/build_image_index.py)

## 4. 多层钢筋交点识别

[steel-bar-intersection-recognition](https://github.com/ASUKA36/steel-bar-intersection-recognition)

用深度图拟合地面并与彩色图融合，分离顶层钢筋；再用 YOLOv8n 检测未绑扎和已绑扎交点。MuLSIR-252 测试集 mAP50 为 98.8%，mAP50-95 为 78.5%。发表于 CAC 2025。

代码：[`train.py`](https://github.com/ASUKA36/steel-bar-intersection-recognition/blob/main/train.py) · [`steel.yml`](https://github.com/ASUKA36/steel-bar-intersection-recognition/blob/main/steel.yml)

