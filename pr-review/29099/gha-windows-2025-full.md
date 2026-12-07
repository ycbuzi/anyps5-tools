# #29099 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47689170667
head aa2e03aa5b merged into main 195bf91978 as 4a99af4427; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 2292s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8048; run 2: 99% tests passed, 2 tests failed out of 8048
failing on main too: none
new failures: agc_driver_host_memory_split
failed in one of the two runs only (not counted): agc_pipeline_cache_mapped_stress

## failure output
```
3393/8048 Test #3399: agc_driver_host_memory_split ..............................................................................................***Failed    0.24 sec
FAILED: heap memory grows by the segment heap's
[hostmem-split] private 13 MiB: guest 0, heaps 9 (5), big regions 0 (4), other private 4; mapped 3 (guest 0), image 37 (nv* 0); walk 1.7 ms (heaps 0.1 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 7/0, 1-4 MiB 6/0, 4-16 MiB 2/4, 16-32 MiB 0/0, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 0/0, no-cache 0/0, executable 0/0; most common reserves: 4.00 MiB x1/4, 2.00 MiB x5/0, 0.10 MiB x3/0, 0.00 MiB x2/0; heap 0xd40000 process crt nt lfh: committed 1, uncommitted 0, allocated 0, segments 1/0, large blocks 0/0; heap 0xa10000 nt ?: segments 0/0, large blocks 0/0; heap 0x1430000 nt ?: segments 1/0, large blocks 0/0; heap 0x2d30000 nt ?: segments 1/0, large blocks 0/0; heap 0xfc00340000 nt ?: segments 2/0, large blocks 1/8; resident: guest 0 (locked 0, shared 0), heaps 1 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 0 (locked 0, shared 0), of it write-combined 0 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 0 (locked 0, shared 0), image 8 (locked 0, shared 7); residency walk 0.8 ms
segment heaps share one allocation; 2 segments, 3 large blocks
[hostmem-split] private 92 MiB: guest 0, heaps 92 (6), big regions 0 (4), other private 0; mapped 3 (guest 0), image 37 (nv* 0); walk 4.7 ms (heaps 0.6 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 6/0, 1-4 MiB 6/0, 4-16 MiB 1/0, 16-32 MiB 0/0, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 0/0, no-cache 0/0, executable 0/0; most common reserves: 2.00 MiB x5/0, 0.10 MiB x2/0, 0.00 MiB x2/0, 0.01 MiB x1/0; heap 0xd40000 process crt nt lfh: committed 1, uncommitted 1, allocated 0, segments 2/1, large blocks 0/0; heap 0xa10000 nt ?: segments 0/0, large blocks 0/0; heap 0x1430000 nt ?: segments 1/0, large blocks 0/0; heap 0x2d30000 nt ?: segments 1/0, large blocks 0/0; heap 0xfc01000000 segment ?: segments 2/7, large blocks 3/84; heap 0xfc01100000 segment ?: segments 0/0, large blocks 0/0; resident: guest 0 (locked 0, shared 0), heaps 91 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 0 (locked 0, shared 0), of it write-combined 0 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 0 (locked 0, shared 0), image 8 (locked 0, shared 7); residency walk 2.0 ms
[hostmem-split] private 20 MiB: guest 0, heaps 1 (4), big regions 0 (4), other private 18; mapped 7 (guest 0), image 37 (nv* 0); walk 2.1 ms (heaps 0.1 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 6/0, 1-4 MiB 7/2, 4-16 MiB 1/0, 16-32 MiB 2/16, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 1/2, no-cache 0/0, executable 0/0; most common reserves: 16.00 MiB x2/16, 2.00 MiB x6/2, 0.10 MiB x2/0, 0.00 MiB x2/0; heap 0xd40000 process crt nt lfh: committed 1, uncommitted 1, allocated 0, segments 2/1, large blocks 0/0; heap 0xa10000 nt ?: segments 0/0, large blocks 0/0; heap 0x1430000 nt ?: segments 1/0, large blocks 0/0; heap 0x2d30000 nt ?: segments 1/0, large blocks 0/0; resident: guest 0 (locked 0, shared 0), heaps 1 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 5 (locked 1, shared 0), of it write-combined 1 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 1 (locked 0, shared 1), image 8 (locked 0, shared 7); residency walk 1.1 ms

          Start 3400: agc_driver_idle_store_over_unmap_pipelined_dispatch
3394/8048 Test #3400: agc_driver_idle_store_over_unmap_pipelined_dispatch .......................................................................***Skipped   0.01 sec
          Start 3401: agc_driver_image_converted_format_report
3395/8048 Test #3396: agc_driver_host_allocator .................................................................................................   Passed    1.11 sec
          Start 3402: agc_driver_image_unsigned_packed32_37
3396/8048 Test #3402: agc_driver_image_unsigned_packed32_37 .....................................................................................***Skipped   0.01 sec
          Start 3403: agc_driver_image_unsigned_packed32_41
3397/8048 Test #3403: agc_driver_image_unsigned_packed32_41 .....................................................................................***Skipped   0.01 sec
          Start 3404: agc_driver_image_unsigned_packed32_44
3398/8048 Test #3404: agc_driver_image_unsigned_packed32_44 .....................................................................................***Skipped   0.01 sec
          Start 3405: agc_driver_image_unsigned_packed32_48
3399/8048 Test #3405: agc_driver_image_unsigned_packed32_48 .....................................................................................***Skipped   0.01 sec
          Start 3406: agc_driver_image_packed16_storage_133
3400/8048 Test #3406: agc_driver_image_packed16_storage_133 .....................................................................................***Skipped   0.01 sec
          Start 3407: agc_driver_image_packed16_storage_134
3401/8048 Test #3407: agc_driver_image_packed16_storage_134 .....................................................................................***Skipped   0.01 sec
          Start 3408: agc_driver_image_packed16_storage_135
3402/8048 Test #3408: agc_driver_image_packed16_storage_135 .....................................................................................***Skipped   0.01 sec
          Start 3409: agc_driver_image_packed16_storage_136
--
   2/8048 Test #3399: agc_driver_host_memory_split ..............................................................................................***Failed    0.20 sec
FAILED: heap memory grows by the segment heap's
[hostmem-split] private 13 MiB: guest 0, heaps 9 (5), big regions 0 (4), other private 4; mapped 3 (guest 0), image 37 (nv* 0); w
```
