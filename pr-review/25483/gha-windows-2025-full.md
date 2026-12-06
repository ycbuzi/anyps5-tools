# #25483 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47593772401
head 119879308f merged into main d89e8c4fb4 as 75f141d3b8; runner win25-vs2026 20261129.326.1; WinLibs GCC 15.2.0
build rc 0 in 901s, failed targets 0; run 1: 99% tests passed, 1 tests failed out of 7943; run 2: 99% tests passed, 1 tests failed out of 7943
failing on main too: none
new failures: relinker_game_patch

## failure output
```
7624/7943 Test #7659: relinker_game_patch .......................................................................................................***Failed    0.03 sec
accepted: expected `Instruction truncated after prefixes`

          Start 7660: call_registry_writer
7625/7943 Test #7660: call_registry_writer ......................................................................................................   Passed    0.02 sec
          Start 7661: code_instruction_collector_address_size
7626/7943 Test #7661: code_instruction_collector_address_size ...................................................................................   Passed    0.02 sec
          Start 7662: windows_guest_export_aliases
7627/7943 Test #7662: windows_guest_export_aliases ..............................................................................................   Passed    0.02 sec
          Start 7663: windows_dependency_diagnostics_runtime_dependencies
7628/7943 Test #7663: windows_dependency_diagnostics_runtime_dependencies .......................................................................   Passed    0.01 sec
          Start 7664: windows_dependency_diagnostics_missing_symbol_diamond
7629/7943 Test #7656: mulx_lowering .............................................................................................................   Passed    0.25 sec
          Start 7665: windows_dependency_diagnostics_ordinal_missing
7630/7943 Test #7664: windows_dependency_diagnostics_missing_symbol_diamond .....................................................................   Passed    0.05 sec
          Start 7666: windows_dependency_diagnostics_ordinal_present
7631/7943 Test #7665: windows_dependency_diagnostics_ordinal_missing ............................................................................   Passed    0.05 sec
          Start 7667: windows_dependency_diagnostics_forwarded_missing
7632/7943 Test #7666: windows_dependency_diagnostics_ordinal_present ............................................................................   Passed    0.05 sec
          Start 7668: windows_dependency_diagnostics_forwarded_present
7633/7943 Test #7667: windows_dependency_diagnostics_forwarded_missing ..........................................................................   Passed    0.05 sec
          Start 7669: windows_dependency_diagnostics_forward_cycle_capacity
7634/7943 Test #7668: windows_dependency_diagnostics_forwarded_present ..........................................................................   Passed    0.05 sec
          Start 7670: windows_dependency_diagnostics_mutual_cycle_resolved
7635/7943 Test #7669: windows_dependency_diagnostics_forward_cycle_capacity .....................................................................   Passed    0.05 sec
          Start 7671: windows_dependency_diagnostics_mutual_cycle_missing
--
   1/7943 Test #7659: relinker_game_patch .......................................................................................................***Failed    0.03 sec
accepted: expected `Instruction truncated after prefixes`

          Start 7197: guest_pthread_mutex_contention
   2/7943 Test #4380: agc_shader_replay_requests ................................................................................................   Passed    0.03 sec
          Start 3223: agc_driver_graphics
   3/7943 Test #3575: agc_driver_pm4_replay .....................................................................................................   Passed    0.35 sec
          Start 3212: agc_graphics_profile_draw
   4/7943 Test #3223: agc_driver_graphics .......................................................................................................   Passed   39.78 sec
          Start  248: rebase_verify_shard_2
   5/7943 Test #3212: agc_graphics_profile_draw .................................................................................................   Passed   39.74 sec
          Start  247: rebase_verify_shard_1
   6/7943 Test #7197: guest_pthread_mutex_contention ............................................................................................   Passed   48.47 sec
```
