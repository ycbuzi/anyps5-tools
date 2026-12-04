# #19852 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/47304333640
head 463877e6f8 merged into main fa20db33be as e6ced1d2de; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261129.29.1
vulkan_validation_gate.py exit 2 in 723s; 7 tests (AGC, shader recompiler), each run twice on both sides
new validation messages: none
problems: none
result: not tested: gate exit 2

## candidate-build-1-errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/ShaderResources.cpp.o 
ccache /usr/bin/g++-14 -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -DlibSceAgcDriver_EXPORTS -I/home/runner/w/cand/core/libs -I/home/runner/w/gate/candidate/build/core/libs/prx/libSceAgcDriver/generated -I/home/runner/w/cand/core/shader/recompiler/RdnaDecoder/include -I/home/runner/w/cand/3rdparty/Vulkan-Headers/include -I/home/runner/w/cand/3rdparty/SPIRV-Headers/include -I/home/runner/w/gate/candidate/build/core/libs/prx/libc/run_report_generated -I/home/runner/w/cand/core/shader/recompiler -I/home/runner/w/cand/core/shader/recompiler/ControlFlow/include -I/home/runner/w/cand/core/shader/recompiler/IntermediateRepresentation/include -I/home/runner/w/cand/core/shader/recompiler/Translation/include -I/home/runner/w/cand/core/shader/recompiler/Optimization/include -I/home/runner/w/cand/core/shader/recompiler/SpirvBackend/include -I/home/runner/w/cand/3rdparty/glslang -I/home/runner/w/cand/core/Decoder/Png/include -I/home/runner/w/gate/candidate/build/3rdparty/SDL2/include -I/home/runner/w/gate/candidate/build/3rdparty/SDL2/include/SDL2 -I/home/runner/w/gate/candidate/build/3rdparty/SDL2/include-config-release/SDL2 -I/home/runner/w/cand/3rdparty/zstd/build/cmake/../../lib -isystem /home/runner/w/cand/3rdparty/zstd/lib -isystem /home/runner/w/cand/3rdparty/libjpeg-turbo/src -isystem /home/runner/w/gate/candidate/build/libjpeg-turbo/include -O3 -DNDEBUG -std=c++20 -fPIC -fmacro-prefix-map=/home/runner/w/cand/= -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/ShaderResources.cpp.o -MF core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/ShaderResources.cpp.o.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/ShaderResources.cpp.o -c /home/runner/w/cand/core/libs/prx/libSceAgcDriver/Graphics/src/ShaderResources.cpp
../../../cand/core/libs/prx/libSceAgcDriver/Graphics/src/ShaderResources.cpp: In member function ‘bool AgcDriver::Graphics::ShaderResources::MovedInputsPending(const AgcDriver::Graphics::CompiledShader&) const’:
../../../cand/core/libs/prx/libSceAgcDriver/Graphics/src/ShaderResources.cpp:7927:101: error: no matching function for call to ‘AgcDriver::Graphics::ShaderResources::guestBufferBytes(std::span<const unsigned int>) const’
 7927 |             if (!item.guest || (item.address == descriptor.Base48() && item.size == guestBufferBytes(std::span<const std::uint32_t>(words, 4)))) continue;
      |                                                                                     ~~~~~~~~~~~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
../../../cand/core/libs/prx/libSceAgcDriver/Graphics/src/ShaderResources.cpp:6093:15: note: candidate: ‘uint64_t AgcDriver::Graphics::ShaderResources::guestBufferBytes(const ShaderRecompiler::DescriptorBinding&, std::size_t) const’
 6093 | std::uint64_t ShaderResources::guestBufferBytes(const ShaderRecompiler::DescriptorBinding& binding, std::size_t element) const {
      |               ^~~~~~~~~~~~~~~
../../../cand/core/libs/prx/libSceAgcDriver/Graphics/src/ShaderResources.cpp:6093:15: note:   candidate expects 2 arguments, 1 provided
[1918/4683] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/ResidentMirror.cpp.o
[1919/4683] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/Recorder.cpp.o
[1920/4683] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/GuestBufferMemory.cpp.o

```

## gate.log (end)
```
validation gate: candidate: configure/build failed; see retained log

```
