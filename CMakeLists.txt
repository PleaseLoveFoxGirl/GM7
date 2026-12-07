cmake_minimum_required(VERSION 3.16)
project(GM7 VERSION 0.1.0 LANGUAGES C)

option(BUILD_SHARED_LIBS "Build shared library" ON)
option(GM7_ENABLE_TESTS "Build GM7 tests" ON)

if(MSVC)
	add_compile_options(/utf-8)
endif()

add_library(gmssl
	src/sm3.c
	src/sm4.c
	src/sm4_modes.c
	src/gf128.c
	src/ghash.c
	src/sm4_aead.c
	src/sm2_core.c
	src/sm2_z256.c
	src/sm2.c
	src/sm2_extra.c
	src/sm9_base.c
	src/tls_codec.c
	src/x509_core.c
	src/zuc.c
	src/version.c
)
target_include_directories(gmssl PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/include)
target_compile_definitions(gmssl PUBLIC ENABLE_SM4_CCM=1)
set_target_properties(gmssl PROPERTIES C_STANDARD 99 C_STANDARD_REQUIRED YES C_EXTENSIONS NO)
if(MSVC)
	target_compile_options(gmssl PRIVATE /W4)
	set_target_properties(gmssl PROPERTIES WINDOWS_EXPORT_ALL_SYMBOLS YES)
else()
	target_compile_options(gmssl PRIVATE -Wall -Wextra)
endif()

if(GM7_ENABLE_TESTS)
	enable_testing()
	add_executable(gm7_coretest tests/coretest.c)
	target_link_libraries(gm7_coretest PRIVATE gmssl)
	target_compile_definitions(gm7_coretest PRIVATE GM7_TEST_SLOW)
	set_target_properties(gm7_coretest PROPERTIES C_STANDARD 99 C_STANDARD_REQUIRED YES C_EXTENSIONS NO)
	if(MSVC)
		target_compile_options(gm7_coretest PRIVATE /W4)
	else()
		target_compile_options(gm7_coretest PRIVATE -Wall -Wextra)
	endif()
	add_test(NAME gm7_core COMMAND gm7_coretest)

	add_executable(gm7_aeadtest tests/aeadtest.c)
	target_link_libraries(gm7_aeadtest PRIVATE gmssl)
	set_target_properties(gm7_aeadtest PROPERTIES C_STANDARD 99 C_STANDARD_REQUIRED YES C_EXTENSIONS NO)
	add_test(NAME gm7_aead COMMAND gm7_aeadtest)

	add_executable(gm7_sm2test tests/sm2test.c)
	target_link_libraries(gm7_sm2test PRIVATE gmssl)
	set_target_properties(gm7_sm2test PROPERTIES C_STANDARD 99 C_STANDARD_REQUIRED YES C_EXTENSIONS NO)
	add_test(NAME gm7_sm2 COMMAND gm7_sm2test)

	add_executable(gm7_sm9tlstest tests/sm9tlstest.c)
	target_link_libraries(gm7_sm9tlstest PRIVATE gmssl)
	set_target_properties(gm7_sm9tlstest PROPERTIES C_STANDARD 99 C_STANDARD_REQUIRED YES C_EXTENSIONS NO)
	add_test(NAME gm7_sm9tls COMMAND gm7_sm9tlstest)

	add_executable(gm7_certtest tests/certtest.c)
	target_link_libraries(gm7_certtest PRIVATE gmssl)
	set_target_properties(gm7_certtest PROPERTIES C_STANDARD 99 C_STANDARD_REQUIRED YES C_EXTENSIONS NO)
	add_test(NAME gm7_cert COMMAND gm7_certtest)
endif()
