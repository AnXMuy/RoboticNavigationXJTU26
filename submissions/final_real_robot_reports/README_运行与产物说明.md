# 实验 3-5 与综合报告提交产物说明

仓库地址：https://github.com/AnXMuy/RoboticNavigationXJTU26

本目录整理了实验 3、实验 4、实验 5 的单独报告，以及把 3/4/5 串起来的综合实车报告和综合汇报 PPT。实验 6 仅在实验 5 报告末尾补充思考题和简要结果，不单独成文。

## 文件清单

- `实验3_地图构建实验报告.pdf`
- `实验4_定位实验报告.pdf`
- `实验5_路径规划实验报告.pdf`
- `综合实验报告_建图定位导航实车.pdf`
- `latex/lab3/实验3_地图构建实验报告.tex`
- `latex/lab4/实验4_定位实验报告.tex`
- `latex/lab5/实验5_路径规划实验报告.tex`
- `latex/comprehensive/综合实验报告_建图定位导航实车.tex`
- `latex/`：LaTeX 源文件、图片资源和对应 PDF。实验 3、实验 4、实验 5 均为独立报告，综合报告为新增 LaTeX。
- `综合实验汇报_实验3-5_实车导航.pptx`
- `media/lab3_mapping_rviz_102810.mp4`
- `media/lab4_localization_rviz_104921.mp4`
- `media/real_robot_demo_11s.mp4`
- `media/rviz_navigation_demo_36s.mp4`
- `assets/video_frames/`：从视频中抽取的报告/PPT 封面帧

说明：综合汇报 PPT 的视频页仅嵌入实验 4 定位片段、实验 5 RViz 导航片段和实验 5 实车运动片段；实验 3 建图过程在 PPT 中使用截图和结果页展示。

## 代码运行说明

源码位于仓库 `src` 目录，地图位于 `src/ebot_bringup/maps/nav.pgm` 与 `src/ebot_bringup/maps/nav.yaml`。

### 编译

```bash
cd ~/catkin_ws
cp -r /path/to/RoboticNavigationXJTU26/src .
catkin_make
source devel/setup.bash
```

### 实验 3：建图

仿真建图：

```bash
roslaunch ebot_bringup bringup.launch simulation:=true
roslaunch ebot_bringup slam_gmapping.launch
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
```

实车建图：

```bash
roslaunch ebot_bringup bringup.launch
roslaunch ebot_bringup slam_hector.launch
rosrun teleop_twist_keyboard teleop_twist_keyboard.py
cd src/ebot_bringup/maps
rosrun map_server map_saver -f nav
```

### 实验 4：定位

```bash
roslaunch ebot_bringup bringup.launch
roslaunch ebot_bringup test_amcl.launch
rviz
```

RViz 中添加 Map、LaserScan、TF、RobotModel 和 PoseArray，并使用 `2D Pose Estimate` 初始化 AMCL 位姿。

### 实验 5：导航

```bash
roslaunch ebot_bringup bringup.launch
roslaunch ebot_bringup test_nav.launch
rviz
```

RViz 中添加全局/局部代价地图、全局/局部路径，并使用 `2D Nav Goal` 发布目标点。
