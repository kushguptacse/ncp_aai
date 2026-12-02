# NVIDIA AI platform stack

## Five layers

| Layer | Role in deployment |
| --- | --- |
| 1. Hardware | Data center accelerators such as the H100 and Blackwell-based B200 provide GPU compute and high-bandwidth memory (HBM). NVLink connects GPUs, and InfiniBand connects cluster nodes. [GPU specifications](https://docs.nvidia.com/reference-architectures/hgx-ai-factory-h100-h200-b200/components) · [HGX platform](https://www.nvidia.com/en-us/data-center/hgx/) |
| 2. Acceleration | **CUDA** enables parallel GPU computing. **cuDNN** provides deep learning primitives, and **cuBLAS** provides linear algebra routines. **TensorRT** compiles trained models into optimized inference engines. [CUDA libraries](https://developer.nvidia.com/cuda/cuda-x-libraries) · [TensorRT](https://docs.nvidia.com/deeplearning/tensorrt/latest/architecture/how-trt-works.html) |
| 3. Inference serving | **Triton Inference Server** serves multiple models over HTTP or gRPC. It handles request batching, scheduling, model versioning, and metrics across backends such as TensorRT, PyTorch, and ONNX Runtime. [Triton](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/index.html) |
| 4. Models and runtimes | **NeMo Framework** supports training and customizing models. **NVIDIA NIM** delivers containerized inference services that expose supported models through an API. [NeMo](https://docs.nvidia.com/nemo/) · [NIM](https://docs.nvidia.com/nim/large-language-models/about-nim-llm/overview) |
| 5. Application | The agent calls inference endpoints and coordinates planning, tool execution, memory, and safety checks. **NVIDIA Blueprints** provide reference workflows and code samples. [Blueprints](https://build.nvidia.com/blueprints) |

## Inference in the agent loop

Triton can load an optimized TensorRT engine and serve its predictions. [Triton TensorRT backend](https://docs.nvidia.com/deeplearning/triton-inference-server/user-guide/docs/tensorrt_backend/README.html)

An LLM NIM can stream responses and return structured tool calls, depending on the model and inference engine in the image. For an application-defined tool, the agent executes the call and sends the result back in a subsequent model request. [NIM API](https://docs.nvidia.com/nim/large-language-models/reference/api-reference) · [NIM tool calling](https://docs.nvidia.com/nim/large-language-models/advanced-use-cases/tool-calling-and-mcp)

An agent task can involve several sequential model calls, so per-call inference latency adds up. Serving throughput determines how many requests can be handled under load. Packaged runtimes make model deployment easier to reproduce.

## Deployment trade-offs

- **On-premises** gives the team direct control over hardware and where data is processed. The team provisions and operates GPU capacity.
- **Cloud** offers capacity on demand. Usage costs, network latency, and data residency depend on where and how the workload runs.
- **Edge** processes data close to its source, which can reduce network delays. Device memory, power, and runtime support constrain model choice.
