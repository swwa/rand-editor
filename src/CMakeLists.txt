add_custom_command(
    OUTPUT ${CMAKE_CURRENT_BINARY_DIR}/e.r.c
    COMMAND /bin/sh ${CMAKE_CURRENT_SOURCE_DIR}/newversion
    WORKING_DIRECTORY ${CMAKE_CURRENT_BINARY_DIR}
    COMMENT "Generating e.r.c"
)

set(EDITOR_SOURCES
    e.c e.cm.c e.d.c e.e.c e.f.c e.h.c e.iit.c e.it.c
    e.la.c e.m.c e.main.c e.mk.c e.nm.c e.p.c e.pa.c
    e.profile.c e.put.c e.q.c e.ra.c e.re.c e.ru.c e.sb.c
    e.se.c e.sv.c e.t.c e.tb.c e.tt.c e.u.c e.wi.c e.wk.c e.x.c
    getshort.c getlong.c putshort.c putlong.c
)

add_executable(nle
    ${EDITOR_SOURCES}
    ${CMAKE_CURRENT_BINARY_DIR}/e.r.c
)

target_include_directories(nle PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/la1
    ${CMAKE_SOURCE_DIR}/ff3
    ${CMAKE_SOURCE_DIR}/include
)

target_compile_definitions(nle PRIVATE
    UNIXV7 TERMCAP SYSIII NOSOBUF
)

target_link_libraries(nle PRIVATE la ff -ltermcap)
