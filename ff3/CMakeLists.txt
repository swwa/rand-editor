add_library(ff STATIC
    open.c close.c fd.c free.c getc.c grow.c pos.c
    putc.c read.c seek.c size.c sync.c flush.c
    sort.c write.c point.c move.c fill.c
)

target_include_directories(ff PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_SOURCE_DIR}/include
)

target_compile_definitions(ff PRIVATE UNIXV7)
