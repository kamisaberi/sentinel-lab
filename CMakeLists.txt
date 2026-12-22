cmake_minimum_required(VERSION 3.20)
project(sentinel-lab VERSION 1.0.0 LANGUAGES CXX C)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)

add_compile_options(-O3 -Wall -Wextra -pthread -march=native)

set(CMAKE_SKIP_BUILD_RPATH FALSE)
set(CMAKE_BUILD_WITH_INSTALL_RPATH FALSE)
set(CMAKE_INSTALL_RPATH "/usr/local/lib")
set(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)

option(ENABLE_OPENVINO "Enable Intel OpenVINO Backend (CPU/NPU)" ON)
option(ENABLE_TENSORRT "Enable NVIDIA TensorRT Backend (GPU)" OFF)
option(BUILD_TESTS "Build unit tests" OFF)

include_directories(
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    /usr/local/include
)

find_package(Threads REQUIRED)
find_library(BPF_LIB bpf REQUIRED)
find_library(ELF_LIB elf REQUIRED)
find_library(XINFER_LIB xinfer REQUIRED PATHS /usr/local/lib /usr/lib)
find_library(BLACKBOX_LIB blackbox REQUIRED PATHS /usr/local/lib /usr/lib)
find_package(SentinelCenturyPillars QUIET PATHS /usr/local/lib/cmake/SentinelCenturyPillars)

set(LAB_SOURCES
    src/main.cpp
    src/engine.cpp
    src/ebpf_filter.cpp
    src/benchmarker.cpp
    src/network_ingest.cpp
    src/rest_api.cpp
    src/dimension_handshake.cpp
    src/evt_engine.cpp
    src/adversarial_engine.cpp
    src/pmu_profiler.cpp
    src/drift_profiler.cpp
    src/hil_coupler.cpp
    src/differential_fuzzer.cpp
    src/fdia_engine.cpp
    src/quant_profiler.cpp
    src/pqc_profiler.cpp
    src/stateful_fuzzer.cpp
    src/sidechannel_correlator.cpp
    src/cbf_verifier.cpp
    src/federated_evaluator.cpp
    src/patch_regression_engine.cpp
    src/matrix_inspector.cpp
    src/sensor_audit.cpp
    src/rf_sdr.cpp
    src/acoustic_tdoa.cpp
    src/fluid_shock.cpp
    src/space_avionics.cpp
    src/quantum_metrology.cpp
    src/power_grid.cpp
    src/chemical_gas.cpp
    src/fab_extreme.cpp
    src/marine_subsea.cpp
)

if(ENABLE_OPENVINO)
    add_compile_definitions(SENTINEL_LAB_OPENVINO)
    find_package(OpenVINO REQUIRED)
endif()

if(ENABLE_TENSORRT)
    enable_language(CUDA)
    add_compile_definitions(SENTINEL_LAB_TENSORRT)
    find_package(CUDA REQUIRED)
    find_library(TENSORRT_NVINFER nvinfer REQUIRED)
    include_directories(${CUDA_INCLUDE_DIRS})
endif()

add_executable(sentinel_lab ${LAB_SOURCES})

target_link_libraries(sentinel_lab PRIVATE
    Threads::Threads
    ${BPF_LIB}
    ${ELF_LIB}
    z
    ${XINFER_LIB}
    ${BLACKBOX_LIB}
)

if(SentinelCenturyPillars_FOUND)
    target_link_libraries(sentinel_lab PRIVATE SentinelCenturyPillars::sentinel_century_pillars)
    target_compile_definitions(sentinel_lab PRIVATE SENTINEL_HAS_CENTURY_PILLARS=1)
    message(STATUS "[sentinel-lab] Linked SentinelCenturyPillars SDK (100 Pillars + 15 Frontier Contracts)")
endif()

if(ENABLE_OPENVINO)
    target_link_libraries(sentinel_lab PRIVATE openvino::runtime)
endif()

if(ENABLE_TENSORRT)
    target_link_libraries(sentinel_lab PRIVATE ${CUDA_LIBRARIES} ${TENSORRT_NVINFER})
endif()

install(TARGETS sentinel_lab DESTINATION /usr/local/bin)