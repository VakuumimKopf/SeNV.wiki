### Installation & Setup (ROS2 Humble)

#### Voraussetzungen:

- Ubuntu 22.04
- ROS2 Humble Hawksbill ([https://docs.ros.org/en/humble/Installation.html](https://docs.ros.org/en/humble/Installation.html))

#### Installation von ROS2 Humble (Desktop-Version empfohlen):

```bash
sudo apt update && sudo apt upgrade
sudo apt install ros-humble-desktop
source /opt/ros/humble/setup.bash
```

#### Arbeitsumgebung einrichten:

```bash
mkdir -p ~/senv_ws/src
cd ~/senv_ws/src
git clone <dieses repository>
cd ..
rosdep install --from-paths src --ignore-src -r -y
colcon build
source install/setup.bash
```

#### Notwendige ROS2-Pakete:

```bash
sudo apt install ros-humble-rclcpp ros-humble-std-msgs ros-humble-sensor-msgs ros-humble-nav-msgs ros-humble-geometry-msgs ros-humble-tf2 ros-humble-tf2-ros ros-humble-laser-geometry
```

Optional (für Simulationen, falls benötigt):

```bash
sudo apt install ros-humble-gazebo-ros-pkgs ros-humble-rviz2
```
#### Launch des Projekts:

Nach dem erfolgreichen Build und dem Sourcen der Umgebung (bei neuer Terminal-Sitzung erneut nötig):

```bash
colcon build
source install/setup.bash
```

kann das Projekt mit folgendem Befehl gestartet werden:

```bash
ros2 launch senv launch_senv.py
```

Dieser Befehl startet alle relevanten Nodes gemäß der Konfiguration in der Datei `launch_senv.py`.
