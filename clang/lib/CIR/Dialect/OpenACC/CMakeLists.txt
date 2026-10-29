set(deps)
if(NOT CLANG_BUILT_STANDALONE)
  list(APPEND deps
    MLIRCIRTypeConstraintsIncGen
    MLIRArithOpsIncGen
    MLIRBuiltinLocationAttributesIncGen
    MLIRBytecodeOpInterfaceIncGen
    MLIRCallInterfacesIncGen
  )
endif()

add_clang_library(CIROpenACCSupport
  CIROpenACCTypeInterfaces.cpp
  RegisterOpenACCExtensions.cpp

  DEPENDS
  ${deps}

  LINK_LIBS PUBLIC
  MLIRIR
  MLIRCIR
  MLIROpenACCDialect
  )
