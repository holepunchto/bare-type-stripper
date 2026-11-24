cmake_minimum_required(VERSION 4.0)

find_package(cmake-bare REQUIRED PATHS node_modules/cmake-bare)
find_package(cmake-fetch REQUIRED PATHS node_modules/cmake-fetch)
find_package(cmake-napi REQUIRED PATHS node_modules/cmake-napi)

project(bare_type_stripper C)

fetch_package("github:holepunchto/libnapish#8cbfe78")

add_bare_module(bare_type_stripper)

target_sources(
  ${bare_type_stripper}
  PRIVATE
    binding.c
)

add_napi_module(bare_type_stripper_napi)

target_sources(
  ${bare_type_stripper_napi}
  PRIVATE
    binding.c
)

target_link_libraries(
  ${bare_type_stripper_napi}
  PRIVATE
    napish::static
)
