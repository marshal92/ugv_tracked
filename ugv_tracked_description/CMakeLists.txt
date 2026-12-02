cmake_minimum_required(VERSION 3.22)
project(ugv_tracked_description)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY launch urdf rviz meshes
  DESTINATION share/${PROJECT_NAME}
)

ament_package()