# #28384 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46403408342
head 3e1642269b merged into main dd5412d54e as 170580d80e; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 2 in 531s; 18 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
result: not tested: gate exit 2

## candidate-build-1-errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/Recompiler.cpp.o 
ccache /usr/bin/g++-14 -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -I/home/runner/w/cand/core/libs -I/home/runner/w/cand/core/shader/recompiler -I/home/runner/w/cand/core/shader/recompiler/RdnaDecoder/include -I/home/runner/w/cand/core/shader/recompiler/ControlFlow/include -I/home/runner/w/cand/core/shader/recompiler/IntermediateRepresentation/include -I/home/runner/w/cand/core/shader/recompiler/Translation/include -I/home/runner/w/cand/core/shader/recompiler/Optimization/include -I/home/runner/w/cand/core/shader/recompiler/SpirvBackend/include -I/home/runner/w/cand/3rdparty/SPIRV-Headers/include -I/home/runner/w/cand/3rdparty/glslang -I/home/runner/w/cand/3rdparty/glslang/glslang/.. -I/home/runner/w/gate/candidate/build/include -I/home/runner/w/cand/3rdparty/glslang/SPIRV/.. -O3 -DNDEBUG -std=c++20 -fPIC -fmacro-prefix-map=/home/runner/w/cand/= -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/Recompiler.cpp.o -MF core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/Recompiler.cpp.o.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/shader_recompiler_agc_driver.dir/__/__/__/shader/recompiler/Recompiler.cpp.o -c /home/runner/w/cand/core/shader/recompiler/Recompiler.cpp
../../../cand/core/shader/recompiler/Recompiler.cpp: In function ‘std::vector<unsigned int> ShaderRecompiler::{anonymous}::specializeWords(const ShaderRecompiler::CompiledShaderArtifact&, std::span<const unsigned int>, std::span<const ShaderRecompiler::PipelineSpecializationConstant>, const ShaderRecompiler::SpirvTarget&)’:
../../../cand/core/shader/recompiler/Recompiler.cpp:1198:12: error: ‘FinishSpecializedSpirv’ was not declared in this scope; did you mean ‘SpecializedSpirv’?
 1198 |     return FinishSpecializedSpirv(input.words, target.vulkanVersion, target.spirvVersion, target.nonConstantImageOffsets, input.specialize);
      |            ^~~~~~~~~~~~~~~~~~~~~~
      |            SpecializedSpirv
../../../cand/core/shader/recompiler/Recompiler.cpp: In function ‘std::vector<unsigned int> ShaderRecompiler::{anonymous}::cachedSpecializeWords(const ShaderRecompiler::CompiledShaderArtifact&, std::span<const unsigned int>, std::span<const ShaderRecompiler::PipelineSpecializationConstant>, const ShaderRecompiler::SpirvTarget&)’:
../../../cand/core/shader/recompiler/Recompiler.cpp:1265:22: error: ‘FinishSpecializedSpirv’ was not declared in this scope; did you mean ‘SpecializedSpirv’?
 1265 |         auto fresh = FinishSpecializedSpirv(input.words, target.vulkanVersion, target.spirvVersion, target.nonConstantImageOffsets, input.specialize);
      |                      ^~~~~~~~~~~~~~~~~~~~~~
      |                      SpecializedSpirv
../../../cand/core/shader/recompiler/Recompiler.cpp:1274:17: error: ‘FinishSpecializedSpirv’ was not declared in this scope; did you mean ‘SpecializedSpirv’?

```

## gate.log (end)
```
validation gate: candidate: configure/build failed; see retained log

```
