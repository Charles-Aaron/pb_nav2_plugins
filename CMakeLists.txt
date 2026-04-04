cmake_minimum_required(VERSION 3.5)
project(pb_nav2_plugins)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

## By adding -Wall and -Werror, the compiler does not ignore warnings anymore,
## enforcing cleaner code.
add_definitions(-Wall -Werror)

## Export compile commands for clangd
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

find_package(ament_cmake_auto REQUIRED)
ament_auto_find_build_dependencies()

# Find additional dependencies for new plugins
find_package(visualization_msgs REQUIRED)
find_package(laser_geometry REQUIRED)
find_package(map_msgs REQUIRED)
find_package(message_filters REQUIRED)
find_package(nav2_voxel_grid REQUIRED)
find_package(std_srvs REQUIRED)
find_package(tf2_sensor_msgs REQUIRED)
find_package(angles REQUIRED)
find_package(builtin_interfaces REQUIRED)
find_package(action_msgs REQUIRED)

# Original plugins
ament_auto_add_library(pb_back_up_frees_space_behavior SHARED
  src/behaviors/back_up_free_space.cpp
)

ament_auto_add_library(layers SHARED
  src/layers/intensity_voxel_layer.cpp
)

# New behavior plugin: BackUpTwzFree
include_directories(
  behavior_ext_plugins/include
)

ament_auto_add_library(behavior_ext_plugins_lib SHARED
  behavior_ext_plugins/plugins/back_up_twz_free_action.cpp
)

target_include_directories(behavior_ext_plugins_lib PUBLIC
  behavior_ext_plugins/include
)

ament_target_dependencies(behavior_ext_plugins_lib
  rclcpp
  rclcpp_action
  rclcpp_lifecycle
  std_msgs
  visualization_msgs
  nav2_util
  nav2_msgs
  nav_msgs
  geometry_msgs
  tf2_ros
  nav2_costmap_2d
  nav2_core
  pluginlib
  nav2_behaviors
)

target_compile_definitions(behavior_ext_plugins_lib PUBLIC "PLUGINLIB__DISABLE_BOOST_FUNCTIONS")

# New costmap plugins: ObstacleLayerIntensity and VoxelLayerIntensity
include_directories(
  costmap_intensity/include
)

ament_auto_add_library(costmap_intensity_core SHARED
  costmap_intensity/plugins/obstacle_layer.cpp
  costmap_intensity/plugins/voxel_layer.cpp
)

target_include_directories(costmap_intensity_core PUBLIC
  costmap_intensity/include
)

ament_target_dependencies(costmap_intensity_core
  geometry_msgs
  laser_geometry
  map_msgs
  message_filters
  nav2_msgs
  nav2_util
  nav2_voxel_grid
  nav2_costmap_2d
  nav_msgs
  pluginlib
  rclcpp
  rclcpp_lifecycle
  sensor_msgs
  std_msgs
  std_srvs
  tf2
  tf2_geometry_msgs
  tf2_ros
  tf2_sensor_msgs
  visualization_msgs
  angles
)

if(BUILD_TESTING)
  set(ament_cmake_clang_format_CONFIG_FILE "${CMAKE_SOURCE_DIR}/.clang-format")
  set(ament_cmake_clang_tidy_CONFIG_FILE "${CMAKE_SOURCE_DIR}/.clang-tidy")
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

pluginlib_export_plugin_description_file(nav2_core behavior_plugin.xml)
pluginlib_export_plugin_description_file(nav2_costmap_2d costmap_plugins.xml)

ament_auto_package()
