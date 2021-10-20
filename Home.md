# Learning Roadmap

See [ORT Mindmap](http://www.xmind.net/m/a96LYM) for an alternate way of visualizing the relationships between these topics (right click and hold to drag, ctrl+scroll to zoom).

### Basic

- InferenceSession/ORTModule
- Graph/Node/NodeArg
- [Ops and Kernels](https://github.com/microsoft/onnxruntime/wiki/Ops-and-Kernels)
- ORTValue/Tensor
- GraphTransformer
- [Per-op Gradient Building](https://github.com/microsoft/onnxruntime/wiki/Per-Op-Gradient-Building)
- [Performance Investigation](https://github.com/microsoft/onnxruntime/wiki/Performance-Investigation)

### Intermediate

- [ExecutionProvider](https://github.com/microsoft/onnxruntime/wiki/ExecutionProvider)
- IOBinding/dlpack
- PyBind
- Gradient Graph Building
- [CUDA Programming](https://github.com/microsoft/onnxruntime/wiki/CUDA-Programming)

### Advanced

- [Execution Engine](https://github.com/microsoft/onnxruntime/wiki/Execution-Engine)

	- SessionState
	- ExecutionFrame

- [Memory Management](https://github.com/microsoft/onnxruntime/wiki/Memory-Management)
- Distributed Training

### Domain Experts

- Performance optimization for CUDA kernels
- Hyper-parameter tuning