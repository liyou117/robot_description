cmake_minimum_required(VERSION 3.8)
project(robot_description)

find_package(ament_cmake REQUIRED)

install(
  DIRECTORY
    ranger_air_description/urdf
    ranger_air_description/meshes
  DESTINATION share/${PROJECT_NAME}/ranger_air_description
)

ament_package()
