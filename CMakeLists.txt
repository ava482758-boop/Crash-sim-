cmake_minimum_required(VERSION 3.20)
project(CrashSim LANGUAGES CXX)

add_executable(CrashSim MACOSX_BUNDLE src/main.cpp)
set_target_properties(CrashSim PROPERTIES
  MACOSX_BUNDLE_GUI_IDENTIFIER "com.example.crashsim"
  MACOSX_BUNDLE_BUNDLE_VERSION "1.0"
  MACOSX_BUNDLE_SHORT_VERSION_STRING "1.0"
)
