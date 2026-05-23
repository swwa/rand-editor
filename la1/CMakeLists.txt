add_library(la STATIC
    laopen.c laalign.c lablank.c labsize.c ladeb.c laerr.c
    lafrpl.c lalcnt.c lalcopy.c lalflush.c lalget.c lalpnt.c
    laadv.c lalrpl.c laldel.c lalcol.c lalins.c labreak.c
    laclose.c lalink.c lalrsize.c lalseek.c lalwsize.c
    lacfile.c laint.c laother.c laabort.c
)

target_include_directories(la PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/ff3
    ${CMAKE_SOURCE_DIR}/include
)

target_compile_definitions(la PRIVATE UNIXV7)
target_link_libraries(la PUBLIC ff)
