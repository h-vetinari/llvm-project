set(deps)
if(NOT CLANG_BUILT_STANDALONE)
  list(APPEND deps MLIRPtrMemorySpaceInterfacesIncGen)
endif()

add_clang_library(MLIRCIRAnalysis
  CIRAliasAnalysis.cpp
  CIRBasicAliasAnalysis.cpp

  DEPENDS
  ${deps}

  LINK_LIBS PUBLIC
  MLIRCIR
  MLIRIR
  MLIRAnalysisBase
  MLIRSideEffectInterfaces
)
