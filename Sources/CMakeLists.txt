freetypeswift_add_c_module(CFreeType freetype2)

freetypeswift_add_library(FreeTypeSwift)
target_link_libraries(FreeTypeSwift PUBLIC
  CFreeType)
