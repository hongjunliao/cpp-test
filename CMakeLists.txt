###########################################################################################
#
# This file is PART of cpp-test project
#
# author hongjun.liao <docici@126.com>
# date 2020/6

###########################################################################################

cmake_minimum_required(VERSION 2.8.12)

include(deps/libhp/cmakes/libhp.cmake) # hp_cmake_find_deps
# for libhp
set(LIBHP_WITH_CURL 1 CACHE INTERNAL "LIBHP_WITH_CURL")

# cpp-test
project(cpp-test)

# sources and deps
set(g_withs 1 1)
set(g_hdrs .nullfilesub.h .nullfilesrc.h)
set(g_incs "deps/libhp/include/" "${PROJECT_SOURCE_DIR}/src/  ${PROJECT_BINARY_DIR}/ deps/libhp/deps/")
set(g_deps libhp .src)
set(g_libs libhp "
		src/algs/algorithms4th/bs23tree.cpp
		src/algs/algorithms4th/1.5.c
		src/algs/9787302356288/9787302356288.c
		src/algs/algorithms4th/graph.cpp
		src/algs/algorithms4th/sort.c
		src/algs/algorithms4th/test_graph.cpp
		src/algs/algorithms4th/test_strst.cpp
		src/algs/cti/test_cti_bstree.cpp
		src/algs/cti/test_cti.cpp
		src/algs/cti/test_cti_graph.cpp
		src/algs/cti/test_cti_heap.cpp
		src/algs/cti/test_cti_list.cpp
		src/algs/intro_to_algs3th/16.c
		src/algs/intro_to_algs3th/dynamic_programming.cpp
		src/algs/intro_to_algs3th/radix_tree.cpp
		src/algs/intro_to_algs3th/rb_tree.cpp
		src/algs/intro_to_algs3th/test_binary_search_tree.cpp
		src/algs/intro_to_algs3th/test_rb_tree.cpp
		src/algs/intro_to_algs3th/tree_print.cpp
		src/algs/jzoffer/construct_btree.cpp
		src/algs/jzoffer/ordered_2d_array_search.cpp
		src/algs/jzoffer/print_list_reverse.cpp
		src/algs/jzoffer/stack_queue.cpp
		src/algs/jzoffer/test_jzoffer_main.cpp
		src/algs/jzoffer/test_string.cpp
		src/algs/merge_sort_link_list/merge_sort_link_list2.c
		src/algs/merge_sort_link_list/merge_sort_link_list3.c
		src/algs/merge_sort_link_list/merge_sort_link_list.c
		src/algs/node_pool.cpp
		src/algs/tcp_echo_cli.c
		src/algs/tdarr.cpp
		src/algs/test_cpp11.cpp
		src/algs/test_libocurs.cpp
		src/algs/test_socketpair_fork.c
		src/algs/test_zlib_2.c
		src/algs/trie_st.cpp
		src/algs/udp_echo_cli.c
		src/algs/xhsdk_select_server.cpp
		src/alsa_pcm/alsa_pcm_play_file.c
		src/api_poll/hello_epoll.c
		src/bluez/hello_bluez.c
		src/bluez/rfcomm-client.c
		src/bluez/rfcomm-server.c
		src/boost/test_boost_asio.cc
		src/cairo/test_cairo.cpp
		src/chess/chess_core.cpp
		src/chess/chess_test.cpp
		src/coroutine/test_coroutine.cpp
		src/cpp_test.cpp
		src/cpp/test_cpp.cpp
		src/cygwin_posix_ipc/test_cygwin_posix_ipc.cpp
		src/dbus/test_dbus.c
		src/esayexcel/hello_world.c
		src/ffmpeg/sdlplayer2.cc
		src/ffmpeg/sdlplayer.cc
		src/fork/test_fork.cpp
		src/gdkixbuf/test_gdkixbuf.cpp
		src/gio/test_gio.cpp
		src/glib/test_glib.cpp
		src/gtk/gtk_supper_container.c
		src/gtk/test_gtk.cpp
		src/h323/test_h323.cpp
		src/hexdump.cpp
		src/hiredis/test_hiredis.c
		src/inotify/test_inotify.cpp
		src/json/test_json.cpp
		src/libdb/test_libdb.cpp
		src/libfreeimageplus/test_libfreeimageplus.cpp
		src/liblog4cplus/test_liblog4cplus.cpp
		src/libspice-client-gtk/test_libspice-client-gtk.cpp
		src/llvm/hello_llvm.c
		src/main.c
		src/mem_pool/mem_pool.c
		src/mem/test_mem.cpp
		src/mmpool/mmpool.c
		src/mykeys.cpp
		src/mysql/test_embeded_mysql.c
		src/mysql/test_mysql.c
		src/nghhtp2/libevent-client.c
		src/opencv/test_opencv.cpp
		src/opengl/test_opengl.cpp
		src/openssl/bignum.cpp
		src/openssl/chksum.cpp
		src/parse_nginx_log_field/test_parse_nginx_log_field.cpp
		src/paxos/test_paxos.c
		src/phxecho/echo_server.cpp
		src/phxecho/echo_sm.cpp
		src/phxecho/logger_google/logger_google.cpp
		src/phxecho/logger_google/logger_google_impl.cpp
		src/phxecho/main.cpp
		src/ppm_to_bmp/test_ppm_to_bmp.cpp
		src/protobuf_libev/test_libev.c
		src/protobuf_libev/test_libprotobuf.c
		src/protobuf_libev/test_libprotobuf_libev.c
		src/sdl/sdlmain.c
		src/select/test_select.cpp
		src/sm/test_sm.c
		src/socks/test_socks.cpp
		src/spdlog/test_spdlog.cpp
		src/springboot-sidecar/select-srv.cpp
		src/termios/termio_util.cpp
		src/tts/tts.cpp
		src/udev/test_udev.cpp
		src/usb/hello_libusb.c
		src/usbredirfilter/test_usbredirfilter.cpp
		src/usb/test_libusb.c
		src/uv/uv.c
		src/vocfmt/vocfmt.cpp
		src/win32/exec.cpp
		src/win32_pipe/test_win32_pipe.cpp
		src/win32/sys.cpp
		src/wx/test_libwx.cpp
		src/xcb/test_xcb.cpp
		src/xh_vircam/vircam.cpp
		src/xlib/test_xlib.cpp
		src/zlib/test_zlib.cpp
		"
)

hp_cmake_find_deps(SRCS CPP_TEST_WITH_ deps cmakes g_withs g_hdrs g_incs g_deps g_libs)
#build as library
add_executable(cpp-test ${SRCS})
foreach(dep IN LISTS g_deps  )
	hp_log("cpp-test: dep='${dep}', ${dep}_INCLUDE_DIRS='${${dep}_INCLUDE_DIRS}', ${dep}_LIBRARIES='${${dep}_LIBRARIES}'")
	target_include_directories(cpp-test PRIVATE ${${dep}_INCLUDE_DIRS} )
	target_link_libraries(cpp-test ${${dep}_LIBRARIES} ) 
endforeach() 

###########################################################################################
configure_file("config.h.in" "config.h")


