# #29339 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47689170667
head 23de3a6f97 merged into main 195bf91978 as 4fefbe391b; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 1030s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 8046; run 2: 99% tests passed, 1 tests failed out of 8046
failing on main too: none
new failures: agc_driver_host_memory_split

## failure output
```
3391/8046 Test #3397: agc_driver_host_memory_split ..............................................................................................***Failed    0.31 sec
FAILED: heap memory grows by the segment heap's
[hostmem-split] private 13 MiB: guest 0, heaps 9 (5), big regions 0 (4), other private 4; mapped 3 (guest 0), image 37 (nv* 0); walk 2.3 ms (heaps 0.1 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 10/0, 1-4 MiB 6/0, 4-16 MiB 1/4, 16-32 MiB 0/0, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 0/0, no-cache 0/0, executable 0/0; most common reserves: 4.00 MiB x1/4, 2.00 MiB x6/0, 0.10 MiB x3/0, 0.00 MiB x2/0; heap 0x990000 process crt nt lfh: committed 1, uncommitted 0, allocated 0, segments 1/1, large blocks 0/0; heap 0x220000 nt ?: segments 0/0, large blocks 0/0; heap 0x940000 nt ?: segments 1/0, large blocks 0/0; heap 0x26f0000 nt ?: segments 1/0, large blocks 0/0; heap 0xfc00310000 nt ?: segments 2/0, large blocks 1/8; resident: guest 0 (locked 0, shared 0), heaps 1 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 0 (locked 0, shared 0), of it write-combined 0 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 0 (locked 0, shared 0), image 8 (locked 0, shared 7); residency walk 1.1 ms
segment heaps share one allocation; 2 segments, 3 large blocks
[hostmem-split] private 92 MiB: guest 0, heaps 92 (6), big regions 0 (4), other private 0; mapped 3 (guest 0), image 37 (nv* 0); walk 5.2 ms (heaps 0.8 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 9/0, 1-4 MiB 6/0, 4-16 MiB 0/0, 16-32 MiB 0/0, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 0/0, no-cache 0/0, executable 0/0; most common reserves: 2.00 MiB x6/0, 0.10 MiB x2/0, 0.00 MiB x2/0, 0.01 MiB x1/0; heap 0x990000 process crt nt lfh: committed 1, uncommitted 1, allocated 0, segments 2/1, large blocks 0/0; heap 0x220000 nt ?: segments 0/0, large blocks 0/0; heap 0x940000 nt ?: segments 1/0, large blocks 0/0; heap 0x26f0000 nt ?: segments 1/0, large blocks 0/0; heap 0xfc01000000 segment ?: segments 2/7, large blocks 3/84; heap 0xfc01100000 segment ?: segments 0/0, large blocks 0/0; resident: guest 0 (locked 0, shared 0), heaps 91 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 0 (locked 0, shared 0), of it write-combined 0 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 0 (locked 0, shared 0), image 8 (locked 0, shared 7); residency walk 2.5 ms
[hostmem-split] private 19 MiB: guest 0, heaps 0 (4), big regions 0 (4), other private 18; mapped 7 (guest 0), image 37 (nv* 0); walk 2.6 ms (heaps 0.1 ms); process HeapSummary commits 1; other private by reserve: <1 MiB 9/0, 1-4 MiB 7/2, 4-16 MiB 0/0, 16-32 MiB 2/16, 32-64 MiB 1/0; of it with a guard page 4/0, write-combined 1/2, no-cache 0/0, executable 0/0; most common reserves: 16.00 MiB x2/16, 2.00 MiB x7/2, 0.10 MiB x2/0, 0.00 MiB x2/0; heap 0x990000 process crt nt lfh: committed 1, uncommitted 1, allocated 0, segments 2/0, large blocks 0/0; heap 0x220000 nt ?: segments 0/0, large blocks 0/0; heap 0x940000 nt ?: segments 1/0, large blocks 0/0; heap 0x26f0000 nt ?: segments 1/0, large blocks 0/0; resident: guest 0 (locked 0, shared 0), heaps 0 (locked 0, shared 0), big regions 0 (locked 0, shared 0), other private 5 (locked 1, shared 0), of it write-combined 1 (locked 0, shared 0), mapped guest 0 (locked 0, shared 0), mapped other 1 (locked 0, shared 1), image 8 (locked 0, shared 7); residency walk 1.3 ms

          Start 3398: agc_driver_idle_store_over_unmap_pipelined_dispatch
3392/8046 Test #3398: agc_driver_idle_store_over_unmap_pipelined_dispatch .......................................................................***Skipped   0.01 sec
          Start 3399: agc_driver_image_converted_format_report
3393/8046 Test #3399: agc_driver_image_converted_format_report ..................................................................................***Skipped   0.15 sec
          Start 3400: agc_driver_image_unsigned_packed32_37
3394/8046 Test #3400: agc_driver_image_unsigned_packed32_37 .....................................................................................***Skipped   0.01 sec
          Start 3401: agc_driver_image_unsigned_packed32_41
3395/8046 Test #3401: agc_driver_image_unsigned_packed32_41 .....................................................................................***Skipped   0.02 sec
          Start 3402: agc_driver_image_unsigned_packed32_44
3396/8046 Test #3402: agc_driver_image_unsigned_packed32_44 .....................................................................................***Skipped   0.01 sec
          Start 3403: agc_driver_image_unsigned_packed32_48
3397/8046 Test #3403: agc_driver_image_unsigned_packed32_48 .....................................................................................***Skipped   0.02 sec
          Start 3404: agc_driver_image_packed16_storage_133
3398/8046 Test #3404: agc_driver_image_packed16_storage_133 .....................................................................................***Skipped   0.02 sec
          Start 3405: agc_driver_image_packed16_storage_134
3399/8046 Test #3405: agc_driver_image_packed16_storage_134 .....................................................................................***Skipped   0.02 sec
          Start 3406: agc_driver_image_packed16_storage_135
3400/8046 Test #3406: agc_driver_image_packed16_storage_135 .....................................................................................***Skipped   0.01 sec
          Start 3407: agc_driver_image_packed16_storage_136
--
   2/8046 Test #3397: agc_driver_host_memory_split ..............................................................................................***Failed    0.32 sec
FAILED: heap memory grows by the segment heap's
[hostmem-split] private 13 MiB: guest 0, heaps 9 (5), big regions 0 (4), other private 4; mapped 3 (guest 0), image 37 (nv* 0); wal
```
