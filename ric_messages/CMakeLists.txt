cmake_minimum_required(VERSION 3.8)
project(ric_messages)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)

find_package(std_msgs REQUIRED)
find_package(diagnostic_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(builtin_interfaces REQUIRED)
find_package(rclcpp REQUIRED)

find_package(rosidl_default_generators REQUIRED)
ament_export_dependencies(rosidl_default_runtime)

rosidl_generate_interfaces(${PROJECT_NAME}
  "msg/Area.msg"
  "msg/Dimension.msg"
  "msg/LaneEdge.msg"
  "msg/LaneGraph.msg"
  "msg/LaneNode.msg"
  "msg/Marker.msg"
  "msg/MeshBox.msg"
  "srv/AddArea.srv"
  "srv/ListArea.srv"
  "srv/RemoveArea.srv"
  "srv/UpdateArea.srv"
  "srv/AddLane.srv"
  "srv/ListLane.srv"
  "srv/RemoveLane.srv"
  "srv/UpdateLane.srv"
  "srv/AddMarker.srv"
  "srv/ListMarker.srv"
  "srv/RemoveMarker.srv"
  "srv/UpdateMarker.srv"
  "srv/OverwriteMap.srv"
  "srv/GoToMarker.srv"
  DEPENDENCIES diagnostic_msgs std_msgs geometry_msgs
)

ament_package()
