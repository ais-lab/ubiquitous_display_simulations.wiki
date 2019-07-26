Welcome to the ubiquitous_display_simulations wiki!
#### このパッケージはGAZEBOを使ったUDのシミュレーション用パッケージです

![demo](https://github.com/ais-lab/ubiquitous_display_simulations/wiki/images/demo_ud.gif)

推奨環境
---
- **ubuntu16.04 + ROS kinetic + GAZEBO 7**
- **ubuntu18.04 + ROS melodic + GAZEBO 9**

インストール方法
---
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

- その他のworldファイル
  - test_wolrd.launch
  - test_wolrd_with_actor.launch
  - corridor_test.launch
  - corridor_test_with_actor.launch

UDの制御方法
---
#### パンチルトを制御するトピック
#### プロジェクタを制御するトピック
#### youBotを制御するトピック
