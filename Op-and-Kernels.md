### Understand the difference between Schema and Kernel

### Onnx

- Read onnx.proto and onnx-ml.proto and understand the design principle behind it
- Get familiar with the Onnx Operaters: https://github.com/onnx/onnx/blob/master/docs/Operators.md

	- Must know: Dropout, MatMul, Gemm, Transpose, ReduceSum, Reshape

- Understand the concept and purpose of opset, domain

	- When to use which? 

		- onnx domain
		- msdomain

- Understand the C++ data structure in onnx::TensorProto, onnx::AttributeProto, onnx::TypeProto
- Understand how Shape and Type Inference works in the schema definition
- Function Ops

### Op Schema

- Understand the difference among the following 3 sets of schema. When to use which?

	- Onnx's op Schema (onnx repo: defs.cc)
	- contrib ops (contrib_defs.cc)

		- Good to know: LayerNorm, Gelu

	- training ops (training_op_defs.cc)

- Action: Add an op or update an op's schema to get hands-on experience 

### Op Kernels

- Kernel Declaration and Registory

	- Understand when to use which registry for a kernel
	- Inference Kernels

		- Onnx Op Kernels

			- cpu_execution_provider.cc
			- cuda_execution_provider.cc

		- Contrib Op Kernels

			- cpu_contrib_kernels.cc
			- cuda_contrib_kernels.cc
			- Advance: rocm_contrib_kernels.cc

	- Training Kernels

		- CPU (cpu_training_kernels.cc)
		- CUDA (cuda_training_kernels.cc)
		- Advance: Rocm (rocm_training_kernels.cc)

- Kernel Implementation

	- Tensor vs. OrtValue

		- Read tensor.h and ml_value.h
		- What's the difference between Tensor and OrtValue? Why we need two classes? 
		- How to get a Tensor from OrtValue?
		- How to get data's raw pointer from a Tensor? 

	- Kernel Definition

		- When to use Alias() and VariadicAlias()?
		- How to set TypeConstraint()?
		- When to use InputMemoryType<OrtMemTypeCPUInput>? 

	- CPU Kernel vs. CUDA Kernel

		- What does it mean to have a CPU input/output for a CUDA kernel? 
		- Subtopic 3
		- Subtopic 4

	- Gradient Kernels

		- Examples

			- Easy: DropoutGrad, GeluGrad
			- Medium: GatherGrad
			- Hard: LayerNormalizationGrad

		- Understand how to write unit tests to check gradient's correctness

	- Understand how to user OpTester in UnitTest
	- Action: Implement a kernel to get hands-on experience