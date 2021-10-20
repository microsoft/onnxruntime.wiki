### BFCArena

- Why we need an arena? What problem does it solve?

### Memory Planning

### Memory Pattern

- How does ORT come up with a peak memory consumption? 

### External Torch's CUDACachingAllocator

- How does ORTModule uses pytorch allocator? See [_graph_execution_manager.py](https://github.com/microsoft/onnxruntime/blob/master/orttraining/orttraining/python/training/ortmodule/_graph_execution_manager.py)
- Advanced: What's the difference between BFCArena and CUDACachingAllocator?