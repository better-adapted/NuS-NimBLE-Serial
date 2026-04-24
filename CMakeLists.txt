idf_component_register(
  REQUIRED_IDF_TARGETS
    "esp32"
    "esp32s3"
    "esp32c3"
    "esp32c6"
  INCLUDE_DIRS
    "src"
  SRC_DIRS
    "src"
  REQUIRES
    "arduino"  
    "esp-nimble-cpp"
)

project(nimble-nordic-uart)