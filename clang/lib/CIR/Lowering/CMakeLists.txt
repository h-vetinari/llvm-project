set(LLVM_LINK_COMPONENTS
  Core
  Support
  )

set(deps)
if(NOT CLANG_BUILT_STANDALONE)
  list(APPEND deps
    MLIRBuiltinLocationAttributesIncGen
    MLIRBytecodeOpInterfaceIncGen
  )
endif()

add_clang_library(clangCIRLoweringCommon
  CIRPasses.cpp
  LoweringHelpers.cpp

  DEPENDS
  ${deps}

  LINK_LIBS
  clangCIR
  MLIRCIR
  MLIRCIRTransforms
  MLIRTransforms
  MLIRSupport
  )

add_subdirectory(DirectToLLVM)
