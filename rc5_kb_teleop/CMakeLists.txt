cmake_minimum_required(VERSION 3.8)
project(rc5_kb_teleop)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

foreach(exe rs232_bridge_node keyboard_sender_node jog_all)
  add_executable(${exe} src/${exe}.cpp)
  target_compile_features(${exe} PUBLIC cxx_std_17)
  ament_target_dependencies(${exe} rclcpp std_msgs)
endforeach()

install(TARGETS rs232_bridge_node keyboard_sender_node jog_all
  DESTINATION lib/${PROJECT_NAME})

ament_package()
