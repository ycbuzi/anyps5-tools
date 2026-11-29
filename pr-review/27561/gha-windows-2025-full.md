# #27561 on windows-2025 (full build), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46261322215
head b872084673 merged into main afc754e4c2 as be76722751; runner win25-vs2026 20261123.321.1; WinLibs GCC 15.2.0
build rc 0 in 1268s, failed targets 0; run 1: 99% tests passed, 9 tests failed out of 7457; run 2: 99% tests passed, 10 tests failed out of 7457
failing on main too: none
new failures: guest_freetype_ot guest_freetype_ot_glyph_mutation_patched guest_freetype_ot_module_service_patched guest_freetype_ot_outline_patched guest_freetype_ot_patched guest_freetype_outline_border_Ot_inside_patched guest_freetype_outline_border_Ot_outside_patched guest_freetype_stream_patched patched_libraries
failed in one of the two runs only (not counted): nkwebkit_asyncfilestream

## failure output
```
4501/7457 Test #4518: guest_freetype_ot .........................................................................................................***Failed    0.04 sec
libSceFreeTypeOt: pfr advance null face

          Start 4521: guest_freetype_ot_glyph_mutation_patched
4502/7457 Test #4520: guest_freetype_ot_glyph_mutation ..........................................................................................   Passed    0.02 sec
          Start 4522: guest_freetype_ot_memory
4503/7457 Test #4521: guest_freetype_ot_glyph_mutation_patched ..................................................................................***Failed    0.02 sec
FreeType Ot glyph mutations: load OT provider

          Start 4523: guest_freetype_ot_raccess
4504/7457 Test #4522: guest_freetype_ot_memory ..................................................................................................   Passed    0.02 sec
          Start 4524: guest_freetype_ot_outline
4505/7457 Test #4523: guest_freetype_ot_raccess .................................................................................................   Passed    0.02 sec
          Start 4525: guest_freetype_ot_outline_patched
4506/7457 Test #4524: guest_freetype_ot_outline .................................................................................................   Passed    0.02 sec
          Start 4526: guest_freetype_ot_glyph_slot
4507/7457 Test #4525: guest_freetype_ot_outline_patched .........................................................................................***Failed    0.02 sec
FreeType Ot outline: the module loads

          Start 4527: guest_freetype_ot_size_metrics
4508/7457 Test #4526: guest_freetype_ot_glyph_slot ..............................................................................................   Passed    0.02 sec
          Start 4528: guest_freetype_ot_render_internal
4509/7457 Test #4527: guest_freetype_ot_size_metrics ............................................................................................   Passed    0.02 sec
          Start 4529: guest_freetype_ot_system
4510/7457 Test #4528: guest_freetype_ot_render_internal .........................................................................................   Passed    0.03 sec
          Start 4530: guest_freetype_ot_polar
--
   5/7457 Test #4518: guest_freetype_ot .........................................................................................................***Failed    0.03 sec
libSceFreeTypeOt: pfr advance null face

          Start 4525: guest_freetype_ot_outline_patched
   6/7457 Test #4519: guest_freetype_ot_patched .................................................................................................***Failed    0.03 sec
libSceFreeTypeOt: load requested library

          Start 3249: agc_driver_pm4_replay
   7/7457 Test #4521: guest_freetype_ot_glyph_mutation_patched ..................................................................................***Failed    0.03 sec
FreeType Ot glyph mutations: load OT provider

          Start 4010: agc_shader_replay_requests
   8/7457 Test #4525: guest_freetype_ot_outline_patched .........................................................................................***Failed    0.03 sec
4503/7457 Test #4521: guest_freetype_ot_glyph_mutation_patched ..................................................................................***Failed    0.02 sec
FreeType Ot glyph mutations: load OT provider

          Start 4523: guest_freetype_ot_raccess
4504/7457 Test #4522: guest_freetype_ot_memory ..................................................................................................   Passed    0.02 sec
          Start 4524: guest_freetype_ot_outline
4505/7457 Test #4523: guest_freetype_ot_raccess .................................................................................................   Passed    0.02 sec
          Start 4525: guest_freetype_ot_outline_patched
4506/7457 Test #4524: guest_freetype_ot_outline .................................................................................................   Passed    0.02 sec
          Start 4526: guest_freetype_ot_glyph_slot
4507/7457 Test #4525: guest_freetype_ot_outline_patched .........................................................................................***Failed    0.02 sec
FreeType Ot outline: the module loads

          Start 4527: guest_freetype_ot_size_metrics
4508/7457 Test #4526: guest_freetype_ot_glyph_slot ..............................................................................................   Passed    0.02 sec
          Start 4528: guest_freetype_ot_render_internal
4509/7457 Test #4527: guest_freetype_ot_size_metrics ............................................................................................   Passed    0.02 sec
          Start 4529: guest_freetype_ot_system
4510/7457 Test #4528: guest_freetype_ot_render_internal .........................................................................................   Passed    0.03 sec
          Start 4530: guest_freetype_ot_polar
4511/7457 Test #4529: guest_freetype_ot_system ..................................................................................................   Passed    0.04 sec
          Start 4531: guest_freetype_ot_outline_transform
4512/7457 Test #4530: guest_freetype_ot_polar ...................................................................................................   Passed    0.03 sec
          Start 4532: guest_freetype_ot_stream
4513/7457 Test #4531: guest_freetype_ot_outline_transform .......................................................................................   Passed    0.02 sec
          Start 4533: guest_fs_internal_for_vsh
--
   7/7457 Test #4521: guest_freetype_ot_glyph_mutation_patched ..................................................................................***Failed    0.03 sec
FreeType Ot glyph mutations: load OT provider

          Start 4010: agc_shader_replay_
```
