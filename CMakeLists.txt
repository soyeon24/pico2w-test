# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.2.0)
set(toolchainVersion 14_2_Rel1)
set(picotoolVersion 2.2.0)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
# Pico 2 W 보드 지정
set(PICO_BOARD pico2_w CACHE STRING "Board type")

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)

project(picow_wifi_scan C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

# -----------------------------------------
# 공통 설정: 한국 채널/규격에 맞춰 기본 국가 설정
# (필요 시 KR -> 다른 국가 코드로 변경 가능)
# -----------------------------------------
# 참고: <pico-sdk>/lib/cyw43-driver/src/cyw43_country.h
# CYW43_COUNTRY_KR, US, JP, EU 등 사용 가능
set(WIFI_COUNTRY_DEF CYW43_COUNTRY_KR)

# -----------------------------
# threadsafe_background 타깃
# -----------------------------
add_executable(picow_wifi_scan_background
    picow_wifi_scan.c
)
target_include_directories(picow_wifi_scan_background PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
    ${CMAKE_CURRENT_LIST_DIR}/.. # for common lwipopts (있을 경우)
)
target_link_libraries(picow_wifi_scan_background
    pico_cyw43_arch_lwip_threadsafe_background
    pico_stdlib
)
# 국가 설정 적용
target_compile_definitions(picow_wifi_scan_background PRIVATE
    CYW43_DEFAULT_COUNTRY=${WIFI_COUNTRY_DEF}
)

# USB CDC 표준입출력 활성화, UART 비활성화
if (TARGET tinyusb_device)
    pico_enable_stdio_usb(picow_wifi_scan_background 1)
    pico_enable_stdio_uart(picow_wifi_scan_background 0)
else()
    message(STATUS "TinyUSB submodule not initialized; USB stdio not enabled for picow_wifi_scan_background")
endif()

# UF2/HEX 등 산출물 생성
pico_add_extra_outputs(picow_wifi_scan_background)

# -------------
# poll 타깃
# -------------
add_executable(picow_wifi_scan_poll
    picow_wifi_scan.c
)
target_include_directories(picow_wifi_scan_poll PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
    ${CMAKE_CURRENT_LIST_DIR}/.. # for common lwipopts (있을 경우)
)
target_link_libraries(picow_wifi_scan_poll
    pico_cyw43_arch_lwip_poll
    pico_stdlib
)
# 국가 설정 적용
target_compile_definitions(picow_wifi_scan_poll PRIVATE
    CYW43_DEFAULT_COUNTRY=${WIFI_COUNTRY_DEF}
)

# USB CDC 표준입출력 활성화, UART 비활성화
if (TARGET tinyusb_device)
    pico_enable_stdio_usb(picow_wifi_scan_poll 1)
    pico_enable_stdio_uart(picow_wifi_scan_poll 0)
else()
    message(STATUS "TinyUSB submodule not initialized; USB stdio not enabled for picow_wifi_scan_poll")
endif()

# UF2/HEX 등 산출물 생성
pico_add_extra_outputs(picow_wifi_scan_poll)
