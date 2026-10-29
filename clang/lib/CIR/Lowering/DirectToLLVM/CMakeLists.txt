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

add_clang_library(clangCIRLoweringDirectToLLVM
  LowerToLLVM.cpp
  LowerToLLVMIR.cpp
  LowerToLLVMOffloadPrintf.cpp
  LowerToLLVMOpenCLMetadata.cpp

  DEPENDS
  CIRLowering
  MLIRCIREnumsGen
  MLIRCIROpsIncGen
  MLIRCIROpInterfacesIncGen
  ${deps}

  LINK_LIBS
  clangCIRLoweringCommon
  MLIRCIR
  MLIRCIRTargetLowering
  MLIRCIRTransforms
  MLIRBuiltinToLLVMIRTranslation
  MLIRDLTIDialect
  MLIRFuncDialect
  MLIRLLVMCommonConversion
  MLIRLLVMDialect
  MLIRLLVMToLLVMIRTranslation
  MLIROpenMPDialect
  MLIROpenMPToLLVMConversion
  MLIROpenMPToLLVMIRTranslation
  MLIROpenMPTransforms
  MLIRIR
  )

target_include_directories(clangCIRLoweringDirectToLLVM PRIVATE
  ${CLANG_SOURCE_DIR}/lib/CIR/Dialect/Transforms/TargetLowering
  )
