Welcome to the ubiquitous_display_simulations wiki!
#### GAZEBOを使ったUDのシミュレーション用パッケージです

![demo](https://github.com/ais-lab/ubiquitous_display_simulations/wiki/images/demo_ud.gif)

推奨環境
---
- **ubuntu16.04 + ROS kinetic + GAZEBO 7**
- **ubuntu18.04 + ROS melodic + GAZEBO 9**

インストール方法
---
> 事前に [ubiquitous_display_description](https://github.com/ais-lab/ubiquitous_display_description) パッケージのインストールが必要です

#### 1. ubuntu16.04 + ROS kinetic + GAZEBO 7
    cd {your_ws}/src
    git clone https://github.com/ais-lab/ubiquitous_display_simulations.git
    cd ~/{your_ws}
    catkin_make

#### 2. ubuntu18.04 + ROS melodic + GAZEBO 9
    cd {your_ws}/src
    git clone https://github.com/ais-lab/ubiquitous_display_simulations.git
    cd ubiquitous_display_simulations
    git checkout develop-melodic
    cd ~/{your_ws}
    catkin_make

実行方法
---

    roslaunch ubiquitous_display_gazebo empty.launch

- **その他のworldファイル**
  - test_wolrd.launch
  - test_wolrd_with_actor.launch
  - corridor_test.launch
  - corridor_test_with_actor.launch

UDの制御方法
---
#### パンを制御するトピック(ラジアン)
/ubiquitous_display/pan_controller/command ([std_msgs/Float64](http://docs.ros.org/api/std_msgs/html/msg/Float64.html))
#### パンを制御するトピック(ラジアン)
/ubiquitous_display/tilt_controller/command ([std_msgs/Float64](http://docs.ros.org/api/std_msgs/html/msg/Float64.html))
#### プロジェクタを制御するトピック
/ubiquitous_display/image ([std_msgs/Int32](http://docs.ros.org/api/std_msgs/html/msg/Int32.html))
> 0 (プロジェクタOFF), 1~ (プロジェクタON)

#### youBotを制御するトピック
/cmd_vel ([geometry_msgs/Twist](http://docs.ros.org/api/geometry_msgs/html/msg/Twist.html))

その他
---
- **ROS Kinetic** + **GAZEBO7** での依存パッケージ

    $ sudo apt-get install ros-kinetic-ros-control ros-kinetic-ros-controllers

    $ sudo apt-get install ros-kinetic-gazebo-ros-control

- **モデルの追加** を行う

    hg clone https://bitbucket.org/osrf/gazebo_models ~/.gazebo/models
