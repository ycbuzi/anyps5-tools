# #29548 on Linux under qemu-x86_64 -cpu Westmere (relinker-only build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47817885303
head e77fa0404e merged into main 65164012bc as a5603eeb43; runner ubuntu24 20261129.29.1; GCC 13.3.0; qemu-x86_64 version 8.2.2 (Debian 1:8.2.2+ds-0ubuntu1.20)
71 of 1210 tests under qemu-x86_64 -cpu Westmere; Python-driven tests and child processes run natively; instruction trap check: ok; tests took 111s
Westmere has no AVX: a test that executes --to-avx output fails here by design (main: avx2_twin, lane_split, permute, widen_broadcast lowering), so a new AVX lowering's test is expected in the new list
build rc 0 in 20s, failed targets 0; run 1: 99% tests passed, 7 tests failed out of 1210; run 2: rerun of run 1 failures: 0% tests passed, 7 tests failed out of 7
failing on main too: amd64_only_converter avx2_twin_lowering lane_split_lowering permute_lowering red_zone_framer_execution widen_broadcast_lowering
new failures: reloc_table_bounds

## failure output
```
2/1210 Test  #975: amd64_only_converter ......................................................................................................***Exception: SegFault  0.40 sec
qemu: uncaught target signal 11 (Segmentation fault) - core dumped

          Start  397: web_release
   3/1210 Test  #960: red_zone_framer_execution .................................................................................................***Exception: Illegal  0.41 sec
frameless leaf spilling 0x10 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (47 steps); framed 0x19998 under the clobber (52 steps)
leaf reaching 0x28 below rsp: unframed 0x33330 alone and 0x8787878787878778 under the clobber (56 steps); framed 0x33330 under the clobber (61 steps)
leaf reading its saved rbx at +0x10 moved in place: unframed 0x2aaa8 alone and 0x2d2d2d2d2d2f4f48 under the clobber (46 steps); framed 0x2aaa8 under the clobber (51 steps)
leaf taking the address of a slot 0x20 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (48 steps); framed 0x19998 under the clobber (53 steps)
inflate_fast-shaped leaf allocating 0x40 after six pushes: unframed 0x11110 alone and 0x9696969696976360 under the clobber (46 steps); framed 0x11110 under the clobber (51 steps)
leaf transferring a red-zone spill through xmm4 with movq: unframed 0x1111 alone and 0xa5a5a5a5a5a5a5a5 under the clobber (15 steps); framed 0x1111 under the clobber (20 steps)
frameless leaf spilling 0x10 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (47 steps); framed 0x19998 under the clobber (52 steps)
leaf reaching 0x28 below rsp: unframed 0x33330 alone and 0x8787878787878778 under the clobber (56 steps); framed 0x33330 under the clobber (61 steps)
leaf reading its saved rbx at +0x10 moved in place: unframed 0x2aaa8 alone and 0x2d2d2d2d2d2f4f48 under the clobber (46 steps); framed 0x2aaa8 under the clobber (51 steps)
leaf taking the address of a slot 0x20 below rsp: unframed 0x19998 alone and 0x5a5a5a5a5a5a5a50 under the clobber (48 steps); framed 0x19998 under the clobber (53 steps)
inflate_fast-shaped leaf allocating 0x40 after six pushes: unframed 0x11110 alone and 0x9696969696976360 under the clobber (46 steps); framed 0x11110 under the clobber (51 steps)
leaf transferring a red-zone spill through xmm4 with movq: unframed 0x1111 alone and 0xa5a5a5a5a5a5a5a5 under the clobber (15 steps); framed 0x1111 under the clobber (20 steps)
inflate_fast-shaped leaf with operands at rsp and at 0x60 shifted by 0x20: unframed 0x19998 alone and 0x969696969697ebe8 under the clobber (44 steps); framed 0x19998 under the clobber (59 steps)
leaf shifted by the whole red zone reading its saved rbx at +0x8: unframed 0x2aaa8 alone and 0x2d2d2d2d2d2f4f48 under the clobber (47 steps); framed 0x2aaa8 under the clobber (68 steps)
inflate_fast-shaped leaf comparing at rsp between an add and a jne: unframed 0xcccc alone and 0x9696969696971f1c under the clobber (51 steps); framed 0xcccc under the clobber (64 steps)
leaf comparing at rsp after a load below rsp that heads its loop: unframed 0xcccc alone and 0x9696969696971f1c under the clobber (47 steps); framed 0xcccc under the clobber (60 steps)
leaf without pushes spilling 0x10 below rsp and adding a spill before its ret: unframed 0x1aaa9 alone and 0xfffffffffffffff5 under the clobber (42 steps); framed 0x1aaa9 under the clobber (47 steps)
leaf pushing only rbx, spilling below rsp and adding rbx before its pop: unframed 0x1bbba alone and 0x2d2d2d2d2d2e605a under the clobber (44 steps); framed 0x1bbba under the clobber (49 steps)
frame-pointer leaf without other pushes spilling below rbp: unframed 0x1aaa9 alone and 0xfffffffffffffff5 under the clobber (45 steps); framed 0x1aaa9 under the clobber (50 steps)
leaf without pushes returning its first spill through the first of two widened exits: unframed 0x1111 alone and 0xa5a5a5a5a5a5a5a5 under the clobber (10 steps); framed 0x1111 under the clobber (15 steps)
leaf without pushes returning its second spill through the widened exit a jne reaches: unframed 0x2222 alone and 0xa5a5a5a5a5a5a5a5 under the clobber (10 steps); framed 0x2222 under the clobber (15 steps)
1210/1210 Test  #938: avx2_twin_lowering ........................................................................................................***Exception: Illegal  0.25 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped


99% tests passed, 7 tests failed out of 1210

Label Time Summary:
relinker                 =   3.07 sec*proc (9 tests)
tls_function_coverage    =  12.17 sec*proc (34 tests)

Total Test time (real) = 110.11 sec

The following tests FAILED:
	938 - avx2_twin_lowering (ILLEGAL)
	939 - lane_split_lowering (ILLEGAL)
	940 - permute_lowering (ILLEGAL)
	941 - widen_broadcast_lowering (ILLEGAL)
	960 - red_zone_framer_execution (ILLEGAL)
	975 - amd64_only_converter (SEGFAULT)
	1205 - reloc_table_bounds (Failed)
Errors while running CTest
 325/1210 Test  #939: lane_split_lowering .......................................................................................................***Exception: Illegal  0.29 sec
qemu: uncaught target signal 4 (Illegal instruction) - core dumped

          Start 1050: ignored_string_segments
 326/1210 Test #1161: local_defined_relocations .................................................................................................   Passed    0.38 sec
          Start  449: check_compile_modes_test_forwarded_response_operands_cannot_hide_actions
 327/1210 Test #1058: executable_segments .......................................................................................................   Passed    0.43 sec
          Start  968: symlink_file_writer_binary
 328/1210 Test  #578: trace_digest_TraceDigestTests_test_trace_tools_reject_a_run_report_as_an_event_trace ......................................   Passed    0.34 sec
          Start  415: check_compile_modes_test_gcc_program_and_category_help_cannot
```
