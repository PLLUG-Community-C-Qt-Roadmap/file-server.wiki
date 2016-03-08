When running CMake use next arguments:
>-DBOOST_ROOT=/your-boost-directory/include/boost-1_60   
>-DBOOST_LIBRARYDIR=/your-boost-directory/lib

This will set your BOOST_ROOT and BOOST_LIBRARYDIR variables in correct way 
so your IDE will be able to find Boost libraries.  

CMakeLists.txt:  

> `project(project_name)  `  
> `cmake_minimum_required(VERSION 2.8)  `  
> `aux_source_directory(. SRC_LIST)  `  

> `set (Boost_USE_STATIC_LIBS ON)  `  
> `set (Boost_USE_MULTITHREADED ON)  `  
> `set (Boost_USE_STATIC_RUNTIME OFF)  `  

> `find_package (Boost 1.60.0 REQUIRED  COMPONENTS regex date_time filesystem system)  `  

> `include_directories(${Boost_INCLUDE_DIRS})  `  

> `add_executable(${PROJECT_NAME} ${SRC_LIST})  `  

> `target_link_libraries (${PROJECT_NAME} ${Boost_LIBRARIES})  `  


