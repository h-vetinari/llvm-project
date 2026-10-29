set(deps)
if(NOT CLANG_BUILT_STANDALONE)
  list(APPEND deps MLIRMemorySlotInterfacesIncGen)
endif()

add_clang_library(CIROpenMPSupport
  RegisterOpenMPExtensions.cpp

  DEPENDS
  MLIRCIROpsIncGen
  ${deps}

  LINK_LIBS PUBLIC
  MLIRIR
  MLIRCIR
  MLIROpenMPDialect
  )
