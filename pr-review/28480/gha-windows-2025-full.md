# #28480 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46553189375
head 94cbbfffdf merged into main f670bccbdf as 83b64f8466; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 896s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7493; run 2: 99% tests passed, 2 tests failed out of 7493
failing on main too: none
new failures: agc_shader_memory_coherent_atomic_loads
failed in one of the two runs only (not counted): guest_select

## failure output
```
4020/7493 Test #4025: agc_shader_memory_coherent_atomic_loads ...................................................................................***Failed    0.99 sec
pending branch capture passed
pointer table unwritten reuse passed
descriptor Phi: skipped mapped, unmapped and null reads stay null; taken unmapped reads fail
scalar cache coherence: s_buffer_load glc loads=[buffers] stores=[buffers_coherent]

          Start 4033: agc_shader_replay_tool
4021/7493 Test #4024: agc_shader_memory .........................................................................................................   Passed    1.29 sec
          Start 4034: agc_shared_write
4022/7493 Test #4034: agc_shared_write ..........................................................................................................   Passed    0.12 sec
          Start 4035: agc_shared_write_partial_collect
4023/7493 Test #4035: agc_shared_write_partial_collect ..........................................................................................   Passed    0.05 sec
          Start 4036: agc_shared_write_partial_collect_two_pass
4024/7493 Test #4036: agc_shared_write_partial_collect_two_pass .................................................................................   Passed    0.06 sec
          Start 4037: agc_snapshot_copy_failure
4025/7493 Test #4037: agc_snapshot_copy_failure .................................................................................................   Passed    0.02 sec
          Start 4038: agc_spirv_branch_targets
4026/7493 Test #4033: agc_shader_replay_tool ....................................................................................................   Passed    0.54 sec
          Start 4042: agc_spirv_failure_text
4027/7493 Test #4038: agc_spirv_branch_targets ..................................................................................................   Passed    0.03 sec
          Start 4043: agc_spirv_lds_atomic_lock
4028/7493 Test #4042: agc_spirv_failure_text ....................................................................................................   Passed    0.04 sec
          Start 4044: agc_spirv_module
4029/7493 Test #4043: agc_spirv_lds_atomic_lock .................................................................................................   Passed    0.04 sec
          Start 4045: agc_spirv_narrow_constant_store
4030/7493 Test #4044: agc_spirv_module ..........................................................................................................   Passed    0.05 sec
--
   3/7493 Test #4025: agc_shader_memory_coherent_atomic_loads ...................................................................................***Failed    0.91 sec
pending branch capture passed
pointer table unwritten reuse passed
descriptor Phi: skipped mapped, unmapped and null reads stay null; taken unmapped reads fail
scalar cache coherence: s_buffer_load glc loads=[buffers] stores=[buffers_coherent]

          Start 4349: guest_ces_unicode_module
   4/7493 Test #4348: guest_ces_unicode .........................................................................................................   Passed   69.57 sec
          Start 6929: guest_file_vector
   5/7493 Test #4349: guest_ces_unicode_module ..................................................................................................   Passed   70.04 sec
          Start 2929: agc_driver_graphics
   6/7493 Test #4353: guest_ces_wide_module .....................................................................................................   Passed   79.98 sec
          Start 2918: agc_graphics_profile_draw
6854/7493 Test #6868: guest_select ..............................................................................................................   Passed    3.91 sec
          Start 6888: guest_socket_descriptors
6855/7493 Test #6888: guest_socket_descriptors ..................................................................................................   Passed    0.08 sec
          Start 6889: guest_kernel_socket_shutdown
6856/7493 Test #6889: guest_kernel_socket_shutdown ..............................................................................................   Passed    0.05 sec
          Start 6890: guest_host_streams
6857/7493 Test #6890: guest_host_streams ........................................................................................................   Passed    0.08 sec
          Start 6891: guest_socket_events
6858/7493 Test #6891: guest_socket_events .......................................................................................................   Passed    1.57 sec
          Start 6892: guest_socket_submitted_records
6859/7493 Test #6892: guest_socket_submitted_records ............................................................................................   Passed    0.03 sec
          Start 6893: guest_socket_connect_listening
6860/7493 Test #6893: guest_socket_connect_listening ............................................................................................   Passed    0.05 sec
          Start 6894: guest_socket_msghdr_iov_bounds
6861/7493 Test #6894: guest_socket_msghdr_iov_bounds ............................................................................................   Passed    0.04 sec
          Start 6895: guest_socket_listen_backlog_bounds
6862/7493 Test #6895: guest_socket_listen_backlog_bounds ........................................................................................   Passed    0.04 sec
          Start 6896: guest_underscore_entries
6863/7493 Test #6896: guest_underscore_entries ..................................................................................................   Passed    0.05 sec
          Start 6897: guest_elf_phdr_match
6864/7493 Test #6897: guest_elf_phdr_match ......................................................................................................   Passed    0.04 sec
          Start 6
```
