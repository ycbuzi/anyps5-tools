# #28980 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47621059187
head bae27fd609 merged into main efbc232f4a as 14c27116a6; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 3259s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8003; run 2: 99% tests passed, 1 tests failed out of 8003
failing on main too: none
new failures: agc_driver_host_memory_split

## failure output
```
3348/8003 Test #3354: agc_driver_host_memory_split ..............................................................................................***Failed    0.23 sec
FAILED: heap memory grows by the segment heap's
[hostmem-split] private 13 MiB: guest 0, heaps 9 (5), big regions 0 (4), other private 4; mapped 3 (guest 0), image 37 (nv* 0); walk 1.8 ms (heaps 0.1 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 8/0, 1-4 MiB 6/0, 4-16 MiB 1/4, 16-32 MiB 0/0, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 0/0, no-cache 0/0, executable 0/0; most common reserves: 4.00 MiB x1/4, 2.00 MiB x5/0, 0.10 MiB x3/0, 0.00 MiB x2/0; heap 0x890000 process crt nt lfh: committed 1, uncommitted 0, allocated 0, segments 1/0, large blocks 0/0; heap 0x3a0000 nt ?: segments 0/0, large blocks 0/0; heap 0xf60000 nt ?: segments 1/0, large blocks 0/0; heap 0x27a0000 nt ?: segments 1/0, large blocks 0/0; heap 0xfc00280000 nt ?: segments 2/0, large blocks 1/8; resident: guest 0 (locked 0, shared 0), heaps 1 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 0 (locked 0, shared 0), of it write-combined 0 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 0 (locked 0, shared 0), image 8 (locked 0, shared 7); residency walk 0.8 ms
segment heaps share one allocation; 2 segments, 3 large blocks
[hostmem-split] private 92 MiB: guest 0, heaps 92 (6), big regions 0 (4), other private 0; mapped 3 (guest 0), image 37 (nv* 0); walk 5.5 ms (heaps 0.7 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 7/0, 1-4 MiB 6/0, 4-16 MiB 0/0, 16-32 MiB 0/0, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 0/0, no-cache 0/0, executable 0/0; most common reserves: 2.00 MiB x5/0, 0.10 MiB x2/0, 0.00 MiB x2/0, 0.01 MiB x1/0; heap 0x890000 process crt nt lfh: committed 1, uncommitted 1, allocated 0, segments 2/1, large blocks 0/0; heap 0x3a0000 nt ?: segments 0/0, large blocks 0/0; heap 0xf60000 nt ?: segments 1/0, large blocks 0/0; heap 0x27a0000 nt ?: segments 1/0, large blocks 0/0; heap 0xfc01000000 segment ?: segments 2/7, large blocks 3/84; heap 0xfc01100000 segment ?: segments 0/0, large blocks 0/0; resident: guest 0 (locked 0, shared 0), heaps 91 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 0 (locked 0, shared 0), of it write-combined 0 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 0 (locked 0, shared 0), image 8 (locked 0, shared 7); residency walk 2.4 ms
[hostmem-split] private 19 MiB: guest 0, heaps 0 (4), big regions 0 (4), other private 18; mapped 7 (guest 0), image 37 (nv* 0); walk 2.1 ms (heaps 0.1 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 7/0, 1-4 MiB 7/2, 4-16 MiB 0/0, 16-32 MiB 2/16, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 1/2, no-cache 0/0, executable 0/0; most common reserves: 16.00 MiB x2/16, 2.00 MiB x6/2, 0.10 MiB x2/0, 0.00 MiB x2/0; heap 0x890000 process crt nt lfh: committed 1, uncommitted 1, allocated 0, segments 2/0, large blocks 0/0; heap 0x3a0000 nt ?: segments 0/0, large blocks 0/0; heap 0xf60000 nt ?: segments 1/0, large blocks 0/0; heap 0x27a0000 nt ?: segments 1/0, large blocks 0/0; resident: guest 0 (locked 0, shared 0), heaps 0 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 5 (locked 1, shared 0), of it write-combined 1 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 1 (locked 0, shared 1), image 8 (locked 0, shared 7); residency walk 1.1 ms

          Start 3355: agc_driver_idle_store_over_unmap_pipelined_dispatch
3349/8003 Test #3355: agc_driver_idle_store_over_unmap_pipelined_dispatch .......................................................................***Skipped   0.01 sec
          Start 3356: agc_driver_image_converted_format_report
3350/8003 Test #3356: agc_driver_image_converted_format_report ..................................................................................***Skipped   0.11 sec
          Start 3357: agc_driver_image_unsigned_packed32_37
3351/8003 Test #3351: agc_driver_host_allocator .................................................................................................   Passed    1.07 sec
          Start 3358: agc_driver_image_unsigned_packed32_41
3352/8003 Test #3357: agc_driver_image_unsigned_packed32_37 .....................................................................................***Skipped   0.01 sec
          Start 3359: agc_driver_image_unsigned_packed32_44
3353/8003 Test #3358: agc_driver_image_unsigned_packed32_41 .....................................................................................***Skipped   0.01 sec
          Start 3360: agc_driver_image_unsigned_packed32_48
3354/8003 Test #3359: agc_driver_image_unsigned_packed32_44 .....................................................................................***Skipped   0.01 sec
          Start 3361: agc_driver_image_packed16_storage_133
3355/8003 Test #3360: agc_driver_image_unsigned_packed32_48 .....................................................................................***Skipped   0.01 sec
          Start 3362: agc_driver_image_packed16_storage_134
3356/8003 Test #3361: agc_driver_image_packed16_storage_133 .....................................................................................***Skipped   0.01 sec
          Start 3363: agc_driver_image_packed16_storage_135
3357/8003 Test #3362: agc_driver_image_packed16_storage_134 .....................................................................................***Skipped   0.01 sec
          Start 3364: agc_driver_image_packed16_storage_136
--
   2/8003 Test #3354: agc_driver_host_memory_split ..............................................................................................***Failed    0.28 sec
FAILED: heap memory grows by the segment heap's
[hostmem-split] private 13 MiB: guest 0, heaps 9 (5), big regions 0 (4), other private 4; mapped 3 (guest 0), image 37 (nv* 0); walk
```
