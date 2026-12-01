# #7668 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46586980813
head cd4b5811a7 merged into main 75b480e9c7 as 22711557d4; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 2 in 317s; 6 tests (AGC), each run twice on both sides
new validation messages: none
problems: none
result: not tested: gate exit 2

## candidate-build-1-errors
```
FAILED: [code=1] core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/PipelineJournal.cpp.o 
ccache /usr/bin/g++-14 -DANYPS5_ENABLE_SPIRV_TOOLS=0 -DAPS5_ENABLE_TIMING_LOG=0 -DlibSceAgcDriver_EXPORTS -I/home/runner/w/cand/core/libs -I/home/runner/w/gate/candidate/build/core/libs/prx/libSceAgcDriver/generated -I/home/runner/w/cand/core/shader/recompiler/RdnaDecoder/include -I/home/runner/w/cand/3rdparty/Vulkan-Headers/include -I/home/runner/w/cand/3rdparty/SPIRV-Headers/include -I/home/runner/w/gate/candidate/build/core/libs/prx/libc/run_report_generated -I/home/runner/w/cand/core/shader/recompiler -I/home/runner/w/cand/core/shader/recompiler/ControlFlow/include -I/home/runner/w/cand/core/shader/recompiler/IntermediateRepresentation/include -I/home/runner/w/cand/core/shader/recompiler/Translation/include -I/home/runner/w/cand/core/shader/recompiler/Optimization/include -I/home/runner/w/cand/core/shader/recompiler/SpirvBackend/include -I/home/runner/w/cand/3rdparty/glslang -I/home/runner/w/cand/core/Decoder/Png/include -I/home/runner/w/gate/candidate/build/3rdparty/SDL2/include -I/home/runner/w/gate/candidate/build/3rdparty/SDL2/include/SDL2 -I/home/runner/w/gate/candidate/build/3rdparty/SDL2/include-config-release/SDL2 -I/home/runner/w/cand/3rdparty/zstd/build/cmake/../../lib -isystem /home/runner/w/cand/3rdparty/zstd/lib -isystem /home/runner/w/cand/3rdparty/libjpeg-turbo/src -isystem /home/runner/w/gate/candidate/build/libjpeg-turbo/include -O3 -DNDEBUG -std=c++20 -fPIC -fmacro-prefix-map=/home/runner/w/cand/= -MD -MT core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/PipelineJournal.cpp.o -MF core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/PipelineJournal.cpp.o.d -o core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/PipelineJournal.cpp.o -c /home/runner/w/cand/core/libs/prx/libSceAgcDriver/Graphics/src/PipelineJournal.cpp
../../../cand/core/libs/prx/libSceAgcDriver/Graphics/src/PipelineJournal.cpp:50:29: error: static assertion failed: State changed: update CanonicalPipelineState and the recipe codec
   50 | static_assert(sizeof(State) == 1008, "State changed: update CanonicalPipelineState and the recipe codec");
      |               ~~~~~~~~~~~~~~^~~~~~~
../../../cand/core/libs/prx/libSceAgcDriver/Graphics/src/PipelineJournal.cpp:50:29: note: the comparison reduces to ‘(1016 == 1008)’
[2056/4657] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/Resources.cpp.o
[2057/4657] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/MemoryAccounting.cpp.o
[2058/4657] Building CXX object core/libs/prx/libSceAgcDriver/CMakeFiles/libSceAgcDriver.dir/Graphics/src/Pipeline.cpp.o
ninja: build stopped: subcommand failed.

```

## gate.log (end)
```
validation gate: candidate: configure/build failed; see retained log

```
