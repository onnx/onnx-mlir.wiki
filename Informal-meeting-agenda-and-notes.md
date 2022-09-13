## Meeting info

Tuesdays from 8 to 9pm EST; Join by [WebEx](https://ibm.webex.com/meet/alexe); agenda and notes are below.

***

## September 20th 2022

**Agenda:**
* Benedikt Mandelkow requested some time to present his use case

**Present:**

**Notes:**

## September 13rd 2022

**Agenda:**
* discussion on ONNX and Torch. RFC is here [#1639](https://github.com/onnx/onnx-mlir/issues/1639).

**Present:**

**Notes:**

## September 6th 2022

**Agenda:**
* request for proposals, older PRs

**Present:** Alexandre, Gong, Philip, Tian, Tong, Tung

**Notes:**
* Will request folks from Torch to present their request for onnx-mlir integration, should spend some time learning more about their projects.
* Discussion: how to handle constant propagation.
  * Philip: Could use ONNX Runtime to compute values.
  * Tung: Issue with ORT and big endian machine, which IBM use extensively.
  * Tian: Could use LLVM JIT support to compile code.
  * Tong: We could have operations that are partially constant, partially not. Examples?
  * Alex: We could compile operations on the fly to evaluate operations with constant.
  * Tung: We could generate for each op a library call using onnx-mlir to evaluate an op with constant inputs.
  * Agreed on opening an issue on this.
* Philip: Migrating to Opset 15 is going well, almost there, next step is 16. 
* Gong: Completed the PR that download benchmarks only once per CI run (as opposed to once per test, which we have many of)
* Alex: Completed PR that treat 1x1 convolutions as matrix multiply, speedup on Z14 of 2-6x, but still not near peek.
* Tung: Shape inference should use the user-given shapes at lowering to Krnl too. Short discussion on how to do it.
* Tong: Progress with handling sequences, provided some thought on symbolic shape inference, in part using memref normalization.