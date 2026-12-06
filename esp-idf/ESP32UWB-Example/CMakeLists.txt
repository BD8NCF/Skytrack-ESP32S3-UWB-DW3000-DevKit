cmake_minimum_required(VERSION 3.16)

# 业务逻辑正式开始
set(EXTRA_COMPONENT_DIRS components/dw3000-decadriver-source/platform/esp-idf)

include($ENV{IDF_PATH}/tools/cmake/project.cmake)
project(ESP32-UWB-Example)

