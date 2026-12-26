idf_component_register(REQUIRES espressif__esp-dl)

if(IDF_VERSION_MAJOR GREATER_EQUAL 6)
  # ESP-DL w starszym esp_afe nie dolacza stdint.h/cstdint wymaganego przez GCC 15 (IDF 6.1+).
  idf_component_get_property(esp_dl_lib espressif__esp-dl COMPONENT_LIB)
  target_compile_options(${esp_dl_lib} PRIVATE
                         "$<$<COMPILE_LANGUAGE:CXX>:-include>"
                         "$<$<COMPILE_LANGUAGE:CXX>:stdint.h>")
endif()
