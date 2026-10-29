include_directories(${CLANG_CIR_MLIR_INCLUDE_DIRS})

add_subdirectory(Dialect)
add_subdirectory(CodeGen)
add_subdirectory(FrontendAction)
add_subdirectory(Interfaces)
add_subdirectory(Lowering)

set(deps)
if(NOT CLANG_BUILT_STANDALONE)
  list(APPEND deps MLIRArithOpsIncGen)
endif()

add_clang_library(CIRRegisterAllDialects
  RegisterAllDialects.cpp

  DEPENDS
  ${deps}

  LINK_LIBS PUBLIC
  MLIRCIR
  CIROpenACCSupport
  CIROpenMPSupport
  MLIRArithDialect
  MLIRDLTIDialect
  MLIRLLVMDialect
)
