To run file-server you need:  
* A C++ compiler with C++11 support. Currently tested with:  
 * MSVC 2013 (32bit)
* Boost 1.54+ for Boost.Variant
* CMake 3.0+ for building




When running CMake use next arguments:
>-DBOOST_ROOT=C:/usr/boost/include/boost-1_60   
>-DBOOST_LIBRARYDIR=C:/usr/boost/lib

This will set your BOOST_ROOT and BOOST_LIBRARYDIR variables in correct way 
so your IDE will be able to find Boost libraries.  

In case this doesn`t help , you can try to set these variables in your CMakeLists.txt:  

`set (BOOST_ROOT C:/usr/boost/include/boost-1_60)`  
`set (BOOST_LIBRARYDIR C:/usr/boost/lib)`  

It is also possible , that your IDE will not see the Boost headers. To fix it , try:  
`set(CMAKE_INCLUDE_CURRENT_DIR ON)`
  
