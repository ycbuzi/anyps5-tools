# #23445 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46216579618
head 1ead62086c merged into main d71093d47d as 38745a5c21; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 0 in 1251s; 4 tests (AGC), each run twice on both sides
new validation messages: none
problems: none
left out (pass without opening Vulkan, so the gate cannot check them): agc_buffer_pool agc_buffer_pool_small_device_no_staging agc_buffer_pool_small_device_shared agc_pipeline_store_lazy_buffer_pool
result: clean
