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
  # Messages and Services go here
  "msg/llm/LLMAudioResponse.msg"
  "srv/llm/LLMAudioRequest.srv"
  "srv/llm/LLMTextRequest.srv"
  "srv/llm/LLMUpdateExhibitContext.srv"
  "srv/llm/LLMUpdateExhibitList.srv"
  "srv/microphone/GetMicrophoneState.srv"
  "srv/microphone/ToggleMicrophone.srv"
  "msg/audio/PlayAudio.msg"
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


if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  # the following line skips the linter which checks for copyrights
  # comment the line when a copyright and license is added to all source files
  set(ament_cmake_copyright_FOUND TRUE)
  # the following line skips cpplint (only works in a git repo)
  # comment the line when this package is in a git repo and when
  # a copyright and license is added to all source files
  set(ament_cmake_cpplint_FOUND TRUE)
  ament_lint_auto_find_test_dependencies()
endif()

ament_package()
