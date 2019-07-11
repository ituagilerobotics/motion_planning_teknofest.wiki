Steps:
1. sudo apt-get update && sudo apt-get upgrade -y
2. sudo usermod -aG dialout $USER
3. chmod +x ubuntu_sim_*
4. ./ubuntu_sim_ros_gazebo.sh
5. pip install pyyaml==3.13 --user
6. cd ~/catkin_ws/src
7. catkin_init_workspace
8. cd ..
9. catkin_make
10. cd src/Firmware/
11. git submodule update --init --recursive
12. chmod +x launch-*
13. ./launch-offb.sh iris
