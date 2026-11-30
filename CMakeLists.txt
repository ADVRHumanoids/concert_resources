cmake_minimum_required(VERSION 3.5)
project(concert_resources)

find_package(ament_cmake REQUIRED)

install(DIRECTORY json models module_addons
        DESTINATION share/${PROJECT_NAME}
)

# module families (e.g. alberoboticsGenB): Robot Design Studio filters modules and addons by them
install(FILES families.yaml
        DESTINATION share/${PROJECT_NAME}
)

ament_package()
