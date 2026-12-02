# #22712 GPU tests on lavapipe (Mesa software Vulkan), GitHub-hosted runner in the fork
run: https://github.com/ycbuzi/AnyPS5/actions/runs/46771916073
head 9d023ce7ed merged into main 7d3d015fee as 12e942bc5f; device llvmpipe (LLVM 20.1.2, 256 bits); driver Mesa 25.2.8-0ubuntu0.24.04.5 (LLVM 20.1.2); GCC 14.2.0; runner ubuntu24 20261122.23.1
vulkan_validation_gate.py exit 1 in 389s; 5 tests (AGC), each run twice on both sides
new validation messages: none
problems: [{"side":"baseline","iteration":1,"returncode":0,"problems":["video_out_flip_controls"]},{"side":"candidate","iteration":1,"returncode":0,"problems":["video_out_flip_controls"]},{"side":"candidate","iteration":2,"returncode":0,"problems":["video_out_flip_controls"]},{"side":"baseline","iteration":2,"returncode":0,"problems":["video_out_flip_controls"]}]
result: regression

## gate.log (end)
```
5 tests, 2 iterations per build; report: /home/runner/w/gate/report.json

```
