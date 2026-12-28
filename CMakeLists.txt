cmake_minimum_required(VERSION 3.14.4)

project(nmea_msgs)

# Default to C++17
if(NOT CMAKE_CXX_STANDARD)
  set(CMAKE_CXX_STANDARD 17)
endif()

find_package(ament_cmake REQUIRED)
find_package(rosidl_default_generators REQUIRED)
find_package(std_msgs REQUIRED)

rosidl_generate_interfaces(${PROJECT_NAME}
   "msg/Sentence.msg"
   "msg/Gpgga.msg"
   "msg/Gpgsa.msg"
   "msg/Gpgst.msg"
   "msg/Gpgsv.msg"
   "msg/GpgsvSatellite.msg"
   "msg/Gprmc.msg"
   "msg/Gpvtg.msg"
   "msg/Gpzda.msg"
   "msg/Gphdt.msg"
   DEPENDENCIES std_msgs
)


ament_export_dependencies(rosidl_default_runtime)

ament_package()
