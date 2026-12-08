# #29652 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47984389248
head 11ba5f28c5 merged into main 1a62cd6a87 as 1f6d63cf57; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 2 in 351s; 5 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
result: not tested: gate exit 2

## candidate-build-1-errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/ShaderDiskCache.cpp.o 
ccache /usr/bin/g++-14 -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -I/home/runner/w/cand/core/libs -I/home/runner/w/cand/core/shader/recompiler -I/home/runner/w/cand/core/shader/recompiler/RdnaDecoder/include -I/home/runner/w/cand/core/shader/recompiler/ControlFlow/include -I/home/runner/w/cand/core/shader/recompiler/IntermediateRepresentation/include -I/home/runner/w/cand/core/shader/recompiler/Translation/include -I/home/runner/w/cand/core/shader/recompiler/Optimization/include -I/home/runner/w/cand/core/shader/recompiler/SpirvBackend/include -I/home/runner/w/cand/3rdparty/SPIRV-Headers/include -I/home/runner/w/cand/3rdparty/glslang -I/home/runner/w/cand/3rdparty/glslang/glslang/.. -I/home/runner/w/gate/candidate/build/include -I/home/runner/w/cand/3rdparty/glslang/SPIRV/.. -O3 -DNDEBUG -std=c++20 -fPIC -fmacro-prefix-map=/home/runner/w/cand/= -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/ShaderDiskCache.cpp.o -MF core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/ShaderDiskCache.cpp.o.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/ShaderDiskCache.cpp.o -c /home/runner/w/cand/core/shader/recompiler/ShaderDiskCache.cpp
../../../cand/core/shader/recompiler/ShaderDiskCache.cpp:150:43: error: static assertion failed: ImageResource changed: update the info encoder
  150 | static_assert(fieldCount<ImageResource>() == 55, "ImageResource changed: update the info encoder");
      |               ~~~~~~~~~~~~~~~~~~~~~~~~~~~~^~~~~
../../../cand/core/shader/recompiler/ShaderDiskCache.cpp:150:43: note: the comparison reduces to ‘(56 == 55)’
[1341/4841] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/StencilReplay.cpp.o
[1342/4841] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/Recompiler.cpp.o
[1343/4841] Performing configure step for 'anyps5_curl_build'
-- The C compiler identification is GNU 14.2.0
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working C compiler: /usr/bin/gcc-14 - skipped

```

## gate.log (end)
```
validation gate: candidate: configure/build failed; see retained log

```
