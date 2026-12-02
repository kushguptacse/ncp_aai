# NVIDIA AI platform stack

**Inference** means running a trained model to produce an output. NVIDIA’s stack connects the GPUs that run the model to the API that an agent calls.

## Five layers

| Layer | What it does |
| --- | --- |
| 1. Hardware | H100 and Blackwell-based GPUs perform the model’s calculations. High-bandwidth memory (HBM) gives them fast access to data. NVLink links GPUs, and InfiniBand connects machines. |
| 2. Acceleration | **CUDA** lets software run work in parallel on GPUs. **cuDNN** provides common neural network operations, and **cuBLAS** handles matrix math. **TensorRT** turns a trained model into an optimized inference engine. |
| 3. Inference serving | **Triton Inference Server** makes models available over HTTP or gRPC. It manages model versions and groups requests into batches so the GPU can process them together. |
| 4. Models and runtimes | **NeMo** helps train models and fine-tune them for a task. **NVIDIA NIM** packages model inference in a container that can be deployed as a service. |
| 5. Application | The application manages the agent’s plan, tools, memory, and safety checks. **NVIDIA Blueprints** provide example workflows. |

## How the layers work together

Deployment example, Triton loads the engine built by TensorRT and handles live requests. NIM packages the serving setup so teams can deploy it as a unit. The application can then call the model as part of a workflow.

`Call the model → run a tool → call the model again with the result`

Each call adds to **latency**, the time the user waits for the task to finish. **Throughput** measures how many requests the inference service can handle in a given time.

## Deployment trade-offs

- **On-premises** runs on the organization’s infrastructure. The team controls where data is processed and operates the GPUs.
- **Cloud** uses a provider’s infrastructure. With a managed inference API, the provider sets prices and request limits.
- **Edge** runs inference near the device or data source. This can reduce network delay, and the model needs to fit the available memory.
