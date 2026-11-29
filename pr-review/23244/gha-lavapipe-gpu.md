# #23244 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46244425169
head cbfb79f339 merged into main 1a438c86b8 as 37bbb4953b; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 0 in 1069s; 5 tests (AGC, shader recompiler, Vulkan), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_runtime_switches agc_runtime_switches_refused agc_runtime_switches_rotated
result: clean
