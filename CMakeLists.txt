cmake_minimum_required(VERSION 3.0)
project(DotWriter)

include(GNUInstallDirs)

set(FILES
    "lib/AttributeSet.cpp"
    "lib/Cluster.cpp"
    "lib/Edge.cpp"
    "lib/Enums.cpp"
    "lib/Graph.cpp"
    "lib/IdManager.cpp"
    "lib/Node.cpp"
    "lib/RootGraph.cpp"
    "lib/Subgraph.cpp"
    "lib/Util.cpp"
)

set(HEADERS
    "lib/Attribute.h"
    "lib/AttributeSet.h"
    "lib/Cluster.h"
    "lib/DotWriter.h"
    "lib/Edge.h"
    "lib/Enums.h"
    "lib/Graph.h"
    "lib/Idable.h"
    "lib/IdManager.h"
    "lib/Node.h"
    "lib/RootGraph.h"
    "lib/Subgraph.h"
    "lib/Util.h"
)

add_library(${PROJECT_NAME} SHARED ${FILES})
set_target_properties(${PROJECT_NAME} PROPERTIES
    SOVERSION "1.0"
    PUBLIC_HEADER "${HEADERS}"
    OUTPUT_NAME "dotwriter"
    CXX_STANDARD              14
    CXX_STANDARD_REQUIRED     YES
    CXX_EXTENSIONS            NO
)

target_include_directories(${PROJECT_NAME} INTERFACE 
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/lib>
)

install(TARGETS ${PROJECT_NAME}
    DESTINATION ${CMAKE_INSTALL_LIBDIR}
    ARCHIVE DESTINATION build/
    PUBLIC_HEADER DESTINATION ${CMAKE_INSTALL_INCLUDEDIR}
)
