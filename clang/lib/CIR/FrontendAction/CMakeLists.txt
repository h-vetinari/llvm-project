set(LLVM_LINK_COMPONENTS
  Core
  FrontendOffloading
  ipo
  Linker
  Support
  )

set(deps)
if(NOT CLANG_BUILT_STANDALONE)
  list(APPEND deps
    MLIRBuiltinLocationAttributesIncGen
    MLIRBytecodeOpInterfaceIncGen
    MLIRBuiltinOpsIncGen
  )
endif()

add_clang_library(clangCIRFrontendAction
  CIRGenAction.cpp
  CIRDiagnosticHandler.cpp

  DEPENDS
  MLIRCIROpsIncGen
  MLIRCIROpInterfacesIncGen
  ${deps}

  LINK_LIBS
  clangAST
  clangBasic
  clangFrontend
  clangCIR
  clangCIRLoweringCommon
  clangCIRLoweringDirectToLLVM
  clangCodeGen
  clangCodeGenUtils
  CIRRegisterAllDialects
  MLIRCIR
  MLIRBytecodeWriter
  MLIRIR
  MLIRParser
  )
