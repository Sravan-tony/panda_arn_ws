ros2 launch panda_description panda_gazebo.launch.py
ros2 launch panda_moveit_config demo.launch.py
ros2 param set /move_group use_sim_time true