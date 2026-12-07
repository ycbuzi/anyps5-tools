# #29392 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47689170667
head 21120f6989 merged into main 195bf91978 as cf0fa432a0; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 723s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8046; run 2: 99% tests passed, 1 tests failed out of 8046
failing on main too: none
new failures: agc_driver_host_memory_split

## failure output
```
3393/8046 Test #3397: agc_driver_host_memory_split ..............................................................................................***Failed    0.23 sec
FAILED: heap memory grows by the segment heap's
[hostmem-split] private 13 MiB: guest 0, heaps 9 (5), big regions 0 (4), other private 4; mapped 3 (guest 0), image 37 (nv* 0); walk 1.7 ms (heaps 0.1 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 9/0, 1-4 MiB 6/0, 4-16 MiB 2/4, 16-32 MiB 0/0, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 0/0, no-cache 0/0, executable 0/0; most common reserves: 4.00 MiB x1/4, 2.00 MiB x5/0, 0.10 MiB x3/0, 0.00 MiB x2/0; heap 0x1240000 process crt nt lfh: committed 1, uncommitted 0, allocated 0, segments 1/0, large blocks 0/0; heap 0xc40000 nt ?: segments 0/0, large blocks 0/0; heap 0x19c0000 nt ?: segments 1/0, large blocks 0/0; heap 0x3180000 nt ?: segments 1/0, large blocks 0/0; heap 0xfc00270000 nt ?: segments 2/0, large blocks 1/8; resident: guest 0 (locked 0, shared 0), heaps 1 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 0 (locked 0, shared 0), of it write-combined 0 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 0 (locked 0, shared 0), image 8 (locked 0, shared 7); residency walk 0.8 ms
segment heaps share one allocation; 2 segments, 3 large blocks
[hostmem-split] private 92 MiB: guest 0, heaps 92 (6), big regions 0 (4), other private 0; mapped 3 (guest 0), image 37 (nv* 0); walk 4.2 ms (heaps 0.6 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 8/0, 1-4 MiB 6/0, 4-16 MiB 1/0, 16-32 MiB 0/0, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 0/0, no-cache 0/0, executable 0/0; most common reserves: 2.00 MiB x5/0, 0.10 MiB x2/0, 0.00 MiB x2/0, 0.01 MiB x1/0; heap 0x1240000 process crt nt lfh: committed 1, uncommitted 1, allocated 0, segments 2/1, large blocks 0/0; heap 0xc40000 nt ?: segments 0/0, large blocks 0/0; heap 0x19c0000 nt ?: segments 1/0, large blocks 0/0; heap 0x3180000 nt ?: segments 1/0, large blocks 0/0; heap 0xfc01000000 segment ?: segments 2/7, large blocks 3/84; heap 0xfc01100000 segment ?: segments 0/0, large blocks 0/0; resident: guest 0 (locked 0, shared 0), heaps 91 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 0 (locked 0, shared 0), of it write-combined 0 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 0 (locked 0, shared 0), image 8 (locked 0, shared 7); residency walk 1.9 ms
[hostmem-split] private 20 MiB: guest 0, heaps 1 (4), big regions 0 (4), other private 18; mapped 7 (guest 0), image 37 (nv* 0); walk 1.9 ms (heaps 0.1 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 8/0, 1-4 MiB 7/2, 4-16 MiB 1/0, 16-32 MiB 2/16, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 1/2, no-cache 0/0, executable 0/0; most common reserves: 16.00 MiB x2/16, 2.00 MiB x6/2, 0.10 MiB x2/0, 0.00 MiB x2/0; heap 0x1240000 process crt nt lfh: committed 1, uncommitted 1, allocated 0, segments 2/1, large blocks 0/0; heap 0xc40000 nt ?: segments 0/0, large blocks 0/0; heap 0x19c0000 nt ?: segments 1/0, large blocks 0/0; heap 0x3180000 nt ?: segments 1/0, large blocks 0/0; resident: guest 0 (locked 0, shared 0), heaps 1 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 5 (locked 1, shared 0), of it write-combined 1 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 1 (locked 0, shared 1), image 8 (locked 0, shared 7); residency walk 1.0 ms

          Start 3400: agc_driver_image_unsigned_packed32_37
3394/8046 Test #3400: agc_driver_image_unsigned_packed32_37 .....................................................................................***Skipped   0.01 sec
          Start 3401: agc_driver_image_unsigned_packed32_41
3395/8046 Test #3401: agc_driver_image_unsigned_packed32_41 .....................................................................................***Skipped   0.01 sec
          Start 3402: agc_driver_image_unsigned_packed32_44
3396/8046 Test #3402: agc_driver_image_unsigned_packed32_44 .....................................................................................***Skipped   0.01 sec
          Start 3403: agc_driver_image_unsigned_packed32_48
3397/8046 Test #3403: agc_driver_image_unsigned_packed32_48 .....................................................................................***Skipped   0.01 sec
          Start 3404: agc_driver_image_packed16_storage_133
3398/8046 Test #3404: agc_driver_image_packed16_storage_133 .....................................................................................***Skipped   0.01 sec
          Start 3405: agc_driver_image_packed16_storage_134
3399/8046 Test #3405: agc_driver_image_packed16_storage_134 .....................................................................................***Skipped   0.01 sec
          Start 3406: agc_driver_image_packed16_storage_135
3400/8046 Test #3406: agc_driver_image_packed16_storage_135 .....................................................................................***Skipped   0.01 sec
          Start 3407: agc_driver_image_packed16_storage_136
3401/8046 Test #3407: agc_driver_image_packed16_storage_136 .....................................................................................***Skipped   0.01 sec
          Start 3408: agc_driver_image_format_131
3402/8046 Test #3408: agc_driver_image_format_131 ...............................................................................................***Skipped   0.01 sec
          Start 3409: agc_driver_image_depth24
--
   2/8046 Test #3397: agc_driver_host_memory_split ..............................................................................................***Failed    0.21 sec
FAILED: heap memory grows by the segment heap's
[hostmem-split] private 13 MiB: guest 0, heaps 9 (5), big regions 0 (4), other private 4; mapped 3 (guest 0), image 37 (nv* 0); walk 1.8 ms (heaps 0.1 ms); process He
```
