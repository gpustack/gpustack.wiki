## Support Matrix

### Hybird Cluster Support

Supports a mix of Linux, Windows, and macOS nodes, as well as a mix of x86_64 and arm64 architectures. It also supports various GPUs/NPUs, including NVIDIA, Apple Metal, AMD, Ascend, Hygon and Moore Threads.

### OS Support

Please refer to: **https://docs.gpustack.ai/latest/installation/installation-requirements/#operating-system-requirements**

### NVIDIA GPU Support

GPUStack now supports all Nvidia GPUs with compute capability from 6.0 to 8.9. For more information, refer to Nvidia’s GPU compute capability guide: **https://developer.nvidia.com/cuda-gpus**.

### NVIDIA Driver and CUDA Requirements

The NVIDIA driver must be `550` or higher.

For non-container installations, `CUDA 12.4` or higher is required, for container installations, CUDA is not necessary.

### Apple Metal GPU Support

Supports the entire Mac M1 to M4 series.

### AMD GPU Support

Please refer to: **https://docs.gpustack.ai/latest/tutorials/running-inference-with-amd-gpus/**

### Ascend NPU Support

Currently, Ascend 910B series (910B1 to 910B4) and 310P are supported. Ascend 910 series (910A, 910B, etc.), 310, and 310B are not supported.

When deploying models, choose the llama-box backend (GGUF model), which only supports `FP16`, `Q8_0`, and `Q4_0` models, and it's recommended to deploy `FP16` models. The vLLM backend currently does not support Ascend NPU. Please follow the release status of vllm-ascend repo: **https://github.com/vllm-project/vllm-ascend**.

### NPU Driver and CANN Requirements

The NPU driver must be `24.1.rc2` or higher.

For non-container installations, `CANN 8.0.RC2.beta1` is required, for container installations, CANN is not necessary.

### Hygon DCU Support

Please refer to: **https://docs.gpustack.ai/latest/tutorials/running-inference-with-hygon-dcus/**

### Moore Threads GPU Support

Please refer to: **https://docs.gpustack.ai/latest/tutorials/running-inference-with-moorethreads-gpus/**

### Audio Models Support

Please refer to: **https://github.com/gpustack/vox-box#supported-models**

### Multi-GPU Scheduling, Parallelism and Distributed Inference

Supports multi-GPU scheduling and parallelism, collectively referred to as distributed inference.

Currently, vLLM tensor parallelism (single machine, multiple GPUs) and llama-box pipeline parallelism (single machine, multi-GPU, multi-node multi-GPU, and heterogeneous multi-GPU) are supported.

However, vLLM pipeline parallelism (multi-node, multi-GPU) is not yet supported. For updates on vLLM multi-node multi-GPU support, please follow this issue: **https://github.com/gpustack/gpustack/issues/750**

Related documentation:

**vLLM**：**https://docs.vllm.ai/en/latest/serving/distributed_serving.html**

**llama-box**：**https://github.com/ggerganov/llama.cpp/tree/master/examples/rpc**

### Function Calling / Tool Calling

Both the vLLM backend and the llama-box backend support Function Calling / Tool Calling, but the model also needs to support it.

## Installation

### Which ports do I need to expose?

Please refer to: **https://docs.gpustack.ai/latest/installation/installation-requirements/**

### How can I resolve the error: `0.0.0.0:40xxx: bind: address already in use` when running GPUStack container?

Using the host network instead of exposing ports:

```
docker run -d --name gpustack \
    --restart=unless-stopped \
    --gpus all \
    --network=host \
    --ipc=host \
    -v gpustack-data:/var/lib/gpustack \
    gpustack/gpustack
```

If port 80 is occupied, change the default port using the `--port` parameter:

```
docker run -d --name gpustack \
    --restart=unless-stopped \
    --gpus all \
    --network=host \
    --ipc=host \
    -v gpustack-data:/var/lib/gpustack \
    gpustack/gpustack \
    --port 9090
```


### How can I change the default GPUStack port?

By default, the GPUStack server uses port 80. You can change it using the following method:

**Script Installation**

- Linux

```bash
sudo vim /etc/systemd/system/gpustack.service
```

Add the `--port` parameter:

```bash
ExecStart=/root/.local/bin/gpustack start --port 9090
```

Save and restart GPUStack:

```bash
sudo systemctl daemon-reload && sudo systemctl restart gpustack
```

- macOS

```bash
sudo launchctl bootout system /Library/LaunchDaemons/ai.gpustack.plist
sudo vim /Library/LaunchDaemons/ai.gpustack.plist
```

```bash
  <array>
    <string>/Users/gpustack/.local/bin/gpustack</string>
    <string>start</string>
    <string>--port</string>
    <string>9090</string>
  </array>
```

Save and start GPUStack:

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/ai.gpustack.plist
```

- Windows

```powershell
nssm edit GPUStack
```

Add parameter after `start`:

```
start --port 9090
```

Save and restart GPUStack:

```powershell
Restart-Service -Name "GPUStack"
```

**Docker Installation**

Add the `--port` parameter at the end of the `docker run` command, as shown below:

```bash
docker run -d --name gpustack \
    --restart=unless-stopped \
    --gpus all \
    --network=host \
    --ipc=host \
    -v gpustack-data:/var/lib/gpustack \
    gpustack/gpustack \
    --port 9090
```

If the host network is not used, only the mapped host port needs to be modified:

```
docker run -d --name gpustack \
    --restart=unless-stopped \
    --gpus all \
    -p 9090:80 \
    -p 10150:10150 \
    -p 40000-41024:40000-41024 \
    -p 50000-51024:50000-51024 \
    --ipc=host \
    -v gpustack-data:/var/lib/gpustack \
    gpustack/gpustack --worker-ip your_host_ip
```

**pip Installation**

```bash
gpustack start --port 9090
```

### Where are models stored?

**Script Installation**

- Linux

The default path is as follows:

```bash
/var/lib/gpustack
```

You can set it to a custom path using the `--data-dir` parameter when running GPUStack:

```bash
sudo vim /etc/systemd/system/gpustack.service
```

Add the `--data-dir` parameter:

```bash
ExecStart=/root/.local/bin/gpustack start --data-dir /data/gpustack-data
```

Save and restart GPUStack:

```bash
sudo systemctl daemon-reload && sudo systemctl restart gpustack
```

- macOS

The default path is as follows:

```bash
/var/lib/gpustack
```

You can set it to a custom path using the `--data-dir` parameter when running GPUStack:

```bash
sudo launchctl bootout system /Library/LaunchDaemons/ai.gpustack.plist
sudo vim /Library/LaunchDaemons/ai.gpustack.plist
```

```bash
  <array>
    <string>/Users/gpustack/.local/bin/gpustack</string>
    <string>start</string>
    <string>--data-dir</string>
    <string>/Users/gpustack/data/gpustack-data</string>
  </array>
```

Save and start GPUStack:

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/ai.gpustack.plist
```

- Windows

The default path is as follows:

```powershell
"$env:APPDATA\gpustack"
```

You can set it to a custom path using the `--data-dir` parameter when running GPUStack:

```powershell
nssm edit GPUStack
```

```
gpustack start --data-dir D:\gpustack-data
```

Save and restart GPUStack:

```powershell
Restart-Service -Name "GPUStack"
```

**Docker Installation**

When running the GPUStack container, the Docker volume is mounted using `-v` parameter. The default data path is under the Docker data directory, specifically in the volumes subdirectory, and the default path is:

```bash
/var/lib/docker/volumes/gpustack-data/_data
```

You can check it by the following method:

```bash
docker volume ls
docker volume inspect gpustack-data
```

If you need to change it to a custom path, modify the mount configuration when running container. For example, to mount the host directory `/data/gpustack`:

```bash
docker run -d --name gpustack \
    --restart=unless-stopped \
    --gpus all \
    -p 80:80 \
    --ipc=host \
    -v /data/gpustack:/var/lib/gpustack  \
    gpustack/gpustack
```

**pip Installation**

```bash
gpustack start --data-dir /data/gpustack-data
```

### How can I install GPUStack in K8s?

Please refer to: **https://github.com/linyinli/gpustack/blob/feat/k8s-manifest/gpustack.yaml**

This example is based on NVIDIA CUDA. You need to configure `NVIDIA Container Runtime` and `nvidia-device-plugin`. Modify the Ingress host as needed, or you can change to NodePort. It mounts an NFS storage, which can be adjusted based on your actual setup. Other backend configurations can be modified in the YAML according to the `Docker Installation`: **https://docs.gpustack.ai/latest/installation/docker-installation/**.

> K8s Installation is not officially supported yet, we are conducting tests.

### What parameters can I set when starting GPUStack?

Please refer to: **https://docs.gpustack.ai/latest/cli-reference/start/**


## Upgrade

### How can I upgrade GPUStack?

Upgrade the server first, then upgrade workers.

**Script Installation**

Re-run the installation command to upgrade GPUStack automatically.

**Docker Installation**

Remove the old version of the GPUStack container and run the new version:

```bash
docker stop $GPUSTACK_CONTAINER_ID
docker rm $GPUSTACK_CONTAINER_ID
# Use the previous running command, replacing with the new image.
docker run ……
```

**pip Installation**

```bash
pip list | grep gpustack
# Linux x86_64
pip install -U gpustack[all]
# Linux arm64
pip install -U gpustack[audio]
```

### How can I upgrade Workers in Bulk?

Batch upgrading is not supported yet. After upgrading the server, you need to upgrade each worker individually.

### How can I upgrade the built-in vLLM?

GPUStack supports multiple versions of inference backends. When deploying a model, you can specify the backend version to use a newly released vLLM version (**https://github.com/vllm-project/vllm/releases**). GPUStack will automatically create a virtual environment using pipx to install it:

<img width="584" alt="faq-customized-backend-version-vllm" src="https://github.com/user-attachments/assets/87a9c8e0-222d-4994-abb3-0692adc1218e" />


If you still need to upgrade the built-in vLLM, you can upgrade vLLM on all worker nodes using the following method:

**Script Installation**

```bash
pipx runpip gpustack list | grep vllm
pipx runpip gpustack install -U vllm
```

**Docker Installation**

```bash
docker exec -it $GPUSTACK_CONTAINER_ID bash
pip list | grep vllm
pip install -U vllm
```

**pip Installation**

```bash
pip list | grep vllm
pip install -U vllm
```

### How can I upgrade the built-in Transformers?

**Script Installation**

```bash
pipx runpip gpustack list | grep transformers
pipx runpip gpustack install -U transformers
```

**Docker Installation**

```bash
docker exec -it $GPUSTACK_CONTAINER_ID bash
pip list | grep transformers
pip install -U transformers
```

**pip Installation**

```bash
pip list | grep transformers
pip install -U transformers
```

### How can I upgrade the built-in llama-box?

GPUStack supports multiple versions of inference backends. When deploying a model, you can specify the backend version to use a newly released llama-box version (**https://github.com/gpustack/llama-box/releases**). GPUStack will automatically download and configure it:

![faq-customized-backend-version-llama-box](https://github.com/user-attachments/assets/3031f9a4-f2ac-45f0-b905-36f28dd1781d)

If you are using distributed inference, you should upgrade llama-box on all worker nodes using the following method:

Download a newly released llama-box binary from **https://github.com/gpustack/llama-box/releases**.

And you need to stop the GPUStack first, then replace the binary, and finally restart the GPUStack. You can check the file location through some directories, for example:

**Script Installation**

```bash
ps -ef | grep llama-box
```

**Docker Installation**

```bash
docker exec -it $GPUSTACK_CONTAINER_ID bash
ps -ef | grep llama-box
```

**pip Installation**

```bash
ps -ef | grep llama-box
```

#### How can I change the registered worker name after hostname changed?

- Linux & macOS

```bash
sudo vim /var/lib/gpustack/worker_name
```

- Windows

Run PowerShell as administrator:

```powershell
Set-Content -Path "$env:APPDATA\gpustack\worker_name" -Value "New-Hostname"
```

#### How can I pin the registered worker name?

**Script Installation**

- Linux

```bash
sudo vim /etc/systemd/system/gpustack.service
```

Add the `--worker-name` parameter:

```bash
ExecStart=/root/.local/bin/gpustack start --worker-name New-Name
```

Save and restart GPUStack:

```bash
sudo systemctl daemon-reload && sudo systemctl restart gpustack
```

- macOS

```bash
sudo launchctl bootout system /Library/LaunchDaemons/ai.gpustack.plist
sudo vim /Library/LaunchDaemons/ai.gpustack.plist
```

```bash
  <array>
    <string>/Users/gpustack/.local/bin/gpustack</string>
    <string>start</string>
    <string>--worker-name</string>
    <string>New-Name</string>
  </array>
```

Save and start GPUStack:

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/ai.gpustack.plist
```

- Windows

```powershell
nssm edit GPUStack
```

```
gpustack start --worker-name New-Name
```

Save and restart GPUStack:

```powershell
Restart-Service -Name "GPUStack"
```

**Docker Installation**

Add the `--worker-name` parameter at the end of the `docker run` command, as shown below:

```bash
docker run -d --name gpustack \
    --restart=unless-stopped \
    --gpus all \
    --network=host \
    --ipc=host \
    -v gpustack-data:/var/lib/gpustack \
    gpustack/gpustack \
    --worker-name New-Name
```

**pip Installation**

```bash
gpustack start --worker-name New-Name
```

### View Logs

#### How can I view the GPUStack logs?

The GPUStack logs provide information on the startup status, calculated model resource requirements, and more. The methods for viewing the GPUStack logs are as follows:

**Script Installation**

- Linux & macOS

```bash
tail -200f /var/log/gpustack.log
```

- Windows

```powershell
Get-Content "$env:APPDATA\gpustack\log\gpustack.log" -Tail 200 -Wait
```

**Docker Installation**

```bash
docker logs $GPUSTACK_CONTAINER_ID
```

**pip Installation**

View the output of `gpustack start`.

#### How can I enable debug mode in GPUStack?

GPUStack server can enable debug mode in the following way:

```bash
curl -X PUT http://localhost/debug/log_level -d "debug"
```

Alternatively, both server and worker can add the `--debug` parameter when running GPUStack:

**Script Installation**

- Linux

```bash
sudo vim /etc/systemd/system/gpustack.service
```

```bash
ExecStart=/root/.local/bin/gpustack start --debug
```

Save and restart GPUStack:

```bash
sudo systemctl daemon-reload && sudo systemctl restart gpustack
```

- macOS

```bash
sudo launchctl bootout system /Library/LaunchDaemons/ai.gpustack.plist
sudo vim /Library/LaunchDaemons/ai.gpustack.plist
```

```bash
  <array>
    <string>/Users/gpustack/.local/bin/gpustack</string>
    <string>start</string>
    <string>--debug</string>
  </array>
```

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/ai.gpustack.plist
```

- Windows

```powershell
nssm edit GPUStack
```

```powershell
gpustack start --debug
```

Save and restart GPUStack:

```powershell
Restart-Service -Name "GPUStack"
```

**Docker Installation**

Add the `--debug` parameter at the end of the `docker run` command, as shown below:

```bash
docker run -d --name gpustack \
    --restart=unless-stopped \
    --gpus all \
    --network=host \
    --ipc=host \
    -v gpustack-data:/var/lib/gpustack \
    gpustack/gpustack \
    --debug
```

**pip Installation**

```bash
gpustack start --debug
```

#### How can I view the RPC server logs?

RPC Server is used for distributed inference of GGUF models. If the model starts abnormally or if there are issues with distributed inference, you can check the RPC Server logs on the corresponding node:

**Script Installation**

- Linux & macOS

The default path is as follows. If the `--data-dir` or `--log-dir` parameters are set, please modify it to the actual path you have configured:

```bash
tail -200f /var/lib/gpustack/log/rpc_server/gpu-0.log
```

Each GPU corresponds to an RPC Server. For other GPU indices, modify it to the actual index:

```bash
tail -200f /var/lib/gpustack/log/rpc_server/gpu-n.log
```

- Windows

The default path is as follows. If the `--data-dir` or `--log-dir` parameters are set, please modify it to the actual path you have configured:

```powershell
Get-Content "$env:APPDATA\gpustack\log\rpc_server\gpu-0.log" -Tail 200 -Wait
```

Each GPU corresponds to an RPC Server. For other GPU indices, modify it to the actual index:

```bash
Get-Content "$env:APPDATA\gpustack\log\rpc_server\gpu-n.log" -Tail 200 -Wait
```

**Docker Installation**

The default path is as follows. If the `--data-dir` or `--log-dir` parameters are set, please modify it to the actual path you have configured:

```bash
docker exec -it $GPUSTACK_CONTAINER_ID tail -200f /var/lib/gpustack/log/rpc_server/gpu-0.log
```

Each GPU corresponds to an RPC Server. For other GPU indices, modify it to the actual index:

```bash
docker exec -it $GPUSTACK_CONTAINER_ID tail -200f /var/lib/gpustack/log/rpc_server/gpu-n.log
```

#### How can I view the model logs?

Click the `View Logs` button in the model instance operations:

<img width="1649" alt="faq-view-model-logs" src="https://github.com/user-attachments/assets/e5553c40-be4f-41ec-b004-821349a34423" />

The model instance logs are stored in the `/var/lib/gpustack/log/serve/` directory of the corresponding worker node or worker container, with the log file named `id.log`, where id is the model instance ID. If the `--data-dir` or `--log-dir` parameter is set, the logs will be stored in the actual path specified by the parameter.

#### How can I enable the backend debug mode?

**llama-box backend (GGUF models)**

Add the `--verbose` parameter and recreate the model instance:

<img width="591" alt="faq-enable-mode-debug-mode-llama-box" src="https://github.com/user-attachments/assets/eed5e882-10ee-4d2d-98b8-5247abfb82c9" />


**vLLM backends (Safetensors models)**

Create or edit `/etc/default/gpustack` , add the `VLLM_LOGGING_LEVEL=DEBUG` environment variable:

```bash
vim /etc/default/gpustack
```

```
VLLM_LOGGING_LEVEL=DEBUG
```

Save and restart GPUStack:

```bash
systemctl restart gpustack
```

### What should I do if the worker is stuck in `Unreachable` state?

Try accessing the URL shown in the error from the server. If the server is running in container, you need to enter the server container to execute the command.

```
curl http://10.10.10.1:10150/healthz
```

### What should I do if the worker is stuck in `NotReady` state?

Check the GPUStack logs on the corresponding worker **https://github.com/gpustack/gpustack/wiki/FAQ#how-can-i-view-the-gpustack-logs**. If there are no abnormalities in the logs, verify that the time zones and system clocks are consistent across all nodes.


### Detect GPUs

#### Why did it fail to detect the Ascend NPU?

**Script Installation**

Check if `npu-smi` can be executed on the host:

```bash
npu-smi info
```

**Docker Installation**

Check if `npu-smi` can be executed in the container:

```bash
docker exec -it $GPUSTACK_CONTAINER_ID bash
npu-smi info
```

If execution fails, ensure the Ascend Docker Runtime is configured.

When the following error occurs, it indicates that other containers are also mounting the NPU device, and sharing is not supported:

```
dcmi model initialized failed, because the device is used. ret is -8020
```

Check if any containers on the host have mounted NPU devices:

```bash
if [ $(docker ps | wc -l) -gt 1 ]; then docker ps | grep -v CONT | awk '{print $1}' | xargs docker inspect --format='{{printf "%.5s" .ID}} {{range .HostConfig.Devices}}{{.PathOnHost}} {{end}}' | sort -k2; fi; echo ok
```

Only mount NPUs that are not mounted by other containers, and specify them using the `ASCEND_VISIBLE_DEVICES` environment variable:

```bash
docker run -d --name gpustack \
    --restart=unless-stopped \
    -e ASCEND_VISIBLE_DEVICES=1,3,5,7 \
    -p 80:80 \
    --ipc=host \
    -v gpustack-data:/var/lib/gpustack \
    gpustack/gpustack:latest-npu
```

## Managing Models

### How can I deploy the model?

#### How can I deploy the model from Hugging Face?

To deploy models from Hugging Face, the server node and the worker nodes where the model instances are scheduled must have access to Hugging Face, or you can use a mirror.

Configure the `hf-mirror.com` mirror:

**Script Installation**

- Linux

Create or edit `/etc/default/gpustack` on **all nodes** , add the `HF_ENDPOINT` environment variable to use `https://hf-mirror.com` as the Hugging Face mirror:

```shell
vim /etc/default/gpustack
```

```shell
HF_ENDPOINT=https://hf-mirror.com
```

Save and restart GPUStack:

```shell
systemctl restart gpustack
```

**Docker Installation**

Add the `HF_ENDPOINT` environment variable when running container, as shown below:

```bash
docker run -d --name gpustack \
    --restart=unless-stopped \
    --gpus all \
    -e HF_ENDPOINT=https://hf-mirror.com \
    --network=host \
    --ipc=host \
    -v gpustack-data:/var/lib/gpustack \
    gpustack/gpustack
```

**pip Installation**

```
HF_ENDPOINT=https://hf-mirror.com gpustack start
```

#### How can I deploy the model from Local Path?

When deploying models from Local Path, it is recommended to upload the model files to each node and maintain the same absolute path. Alternatively, the model instance should be manually scheduled to nodes that have the model files via manual scheduling or label selection. Another option is to mount a shared storage across multiple nodes.

When deploying GGUF models from Local Path, the path must point to the absolute path of the `.gguf` file. For sharded model files, use the absolute path of the first `.gguf` file (00001). If using container installation, the model files must be mounted into the container, and the path should point to the container’s path, not the host’s path.

When deploying Safetensors models from Local Path, the path must point to the absolute path of the model directory which contain `*.safetensors`, `config.json`, and other files. If using container installation, the model files must be mounted into the container, and the path should point to the container’s path, not the host’s path.

#### What should I do if the model is stuck in `Pending` state?

`Pending` means that there are currently no workers meeting the model’s requirements, move the mouse over the `Pending` status to view the reason.

First, check the `Resources`-`Workers` section to ensure that the worker status is Ready.

Then, for different backends:

- llama-box

llama-box uses the [GGUF Parser](https://github.com/gpustack/gguf-parser-go) to calculate the model’s memory requirements. You need to ensure that the allocatable memory is greater than the calculated memory requirements of the model. Note that even if other models are in an `Error` or `Downloading` state, the GPU memory has already been allocated. If you are unsure how much GPU memory the model requires, you can use the [GGUF Parser](https://github.com/gpustack/gguf-parser-go) to calculate it.

The context size for the model also affects the required GPU memory. You can adjust the `--ctx-size` parameter to set a smaller context. In GPUStack, if this parameter is not set, its default value is `8192`. If it is specified in the backend parameters, the actual setting will take effect.

You can adjust it to a smaller context in `Edit Model` → `Advanced` → `Backend Parameters` as needed, for example, `--ctx-size=2048`. However, keep in mind that the max tokens for each inference request is influenced by both the `--ctx-size` and `--parallel` parameters:
`max tokens = context size / parallel`

The default value of `--parallel` is `4`, so in this case, the max tokens would be `512`. If the token count exceeds the max tokens, the inference output will be truncated.

On the other hand, the `--parallel` parameter represents the number of parallel sequences to decode, which can roughly be considered as a setting for the model’s concurrent request handling.

Therefore, it is important to appropriately set the `--ctx-size` and `--parallel` parameters, ensuring that the max tokens for a single request is within the limits and that the available GPU memory can support the specified context size.

If you need to align with Ollama’s configuration, you can refer to the following examples:

For base models, such as `Qwen 2.5` or `Llama 3.3`, set the following parameters in `Edit Model` → `Advanced` → `Backend Parameters`:

```
--ctx-size=2048  
--parallel=1
```

For reasoning models, such as `DeepSeek-R1` or `QwQ`, set the following parameters in `Edit Model` → `Advanced` → `Backend Parameters`:

```
--ctx-size=8192  
--parallel=1  
```

- vLLM

vLLM requires that all GPUs have more than 90% of their memory available by default (controlled by the `--gpu-memory-utilization` parameter). Ensure that there is enough allocatable GPU memory exceeding 90%. Note that even if other models are in an `Error` or `Downloading` state, the GPU memory has already been allocated.

If all GPUs have more than 90% available memory but still show `Pending`, it indicates insufficient memory. For `safetensors` models in BF16 format, the required GPU memory (GB) can be estimated as:
GPU Memory (GB) = Number of Parameters (B) * 2 * 1.2

If the allocatable GPU memory is less than 90%, but you are sure the model can run with a lower allocation, you can adjust the `--gpu-memory-utilization` parameter. For example, add `--gpu-memory-utilization=0.5` in `Edit Model` → `Advanced` → `Backend Parameters` to allocate 50% of the GPU memory.

**Note**: If the model encounters an error after running and the logs show `CUDA: out of memory`, it means the allocated GPU memory is insufficient. You will need to further adjust `--gpu-memory-utilization`, add more resources, or deploy a smaller model.

The context size for the model also affects the required GPU memory. You can adjust the `--max-model-len` parameter to set a smaller context. In GPUStack, if this parameter is not set, its default value is 8192. If it is specified in the backend parameters, the actual setting will take effect.

You can adjust it to a smaller context as needed, for example, `--max-model-len=2048`. However, keep in mind that the max tokens for each inference request cannot exceed the value of `--max-model-len`. Therefore, setting a very small context may cause inference truncation.

The `--enforce-eager` parameter also helps reduce GPU memory usage. However, this parameter in vLLM forces the model to execute in eager execution mode, meaning that operations are executed immediately as they are called, rather than being deferred for optimization in graph-based execution (like in lazy execution). This can make the execution slower but easier to debug. However, it can also reduce performance due to the lack of optimizations provided by graph execution.


#### What should I do if the model is stuck in `Scheduled` state?

Try [restarting the worker service](https://github.com/gpustack/gpustack/wiki/FAQ#how-can-i-manage-the-gpustack-service) where the model is scheduled. If the issue persists, check the worker logs [here](https://github.com/gpustack/gpustack/wiki/FAQ#how-can-i-view-the-gpustack-logs) to analyze the cause.


#### What should I do if the model is stuck in `Error` state?

Move the mouse over the `Error` status to view the reason.

For different backends:

##### vox-box

###### vox_box is not installed

This error indicates that the audio-related packages were not installed when installing GPUStack.

If you installed GPUStack manually via pip, make sure to use:
- `pip install gpustack[audio]` or
- `pip install gpustack[all]`

instead of just `pip install gpustack`.


#### How can I resolve the error *.so: cannot open shared object file: No such file or directory?

If the error occurs during model startup indicating that any `.so` file cannot be opened, for example:

```bash
llama-box: error while loading shared libraries: libcudart.so.12: cannot open shared object file: No such file or directory
```

The cause is that GPUStack doesn’t recognize the `LD_LIBRARY_PATH` environment variable, which may be due to a missing environment variable or unconfigured toolkits (such as CUDA, CANN, etc.) during GPUStack installation.

To check if the environment variable is set:

```bash
echo $LD_LIBRARY_PATH
```

If not configured, here’s an example configuration for CUDA and CANN:

- CUDA

Ensure that the `nvidia-smi` is executable and the NVIDIA driver version is `550` or later:

```bash
nvidia-smi
```

Configure the CUDA environment variables. If not installed, install `CUDA 12.4` or later:

```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/cuda/targets/x86_64-linux/lib
export PATH=$PATH:/usr/local/cuda/bin
echo $LD_LIBRARY_PATH
echo $PATH
```

Create or edit `/etc/default/gpustack` , add the `PATH` and `LD_LIBRARY_PATH` environment variables:

```bash
vim /etc/default/gpustack
```

```bash
LD_LIBRARY_PATH=xxxxx
PATH=xxxxx
```

Save and restart GPUStack:

```bash
systemctl restart gpustack
```

- CANN

Ensure that the `npu-smi` is executable and the NPU driver version is `24.1.rc2` or later:

```bash
npu-smi info
```

Configure the CANN environment variables. If not installed, install `CANN 8.0.RC2.beta1` first:

```bash
source /usr/local/Ascend/ascend-toolkit/set_env.sh
echo $LD_LIBRARY_PATH
echo $PATH
```

Create or edit `/etc/default/gpustack` , add the `PATH` and `LD_LIBRARY_PATH` environment variables:

```bash
vim /etc/default/gpustack
```

```bash
LD_LIBRARY_PATH=xxxxx
PATH=xxxxx
ASCEND_OPP_PATH=/usr/local/Ascend/ascend-toolkit/latest/opp
```

Save and restart GPUStack:

```bash
systemctl restart gpustack
```

#### Why did I see a `status 503` error in the model startup log?

This is a normal startup check. If the model has not yet started, the probe will continue to show `status 503` until the startup is complete. We will optimize the description of this probe information in a future version.

If there are other errors besides `status 503`, you should troubleshoot to identify the issue and resolve the error.

#### Why did it fail to load the model when using the local path?

When deploying a model using Local Path and encountering a `failed to load model` error, you need to check whether the model files exist on the node that the model instance is scheduled to, and if the absolute path is correct.

For GGUF models, you need to specify the absolute path to the `.gguf` file. For sharded models, use the absolute path to the first `.gguf` file (typically 00001).

If using Docker installation, the model files must be mounted into the container. Make sure the path you provide is the one inside the container, not the host path.

<img width="588" alt="faq-deploy-from-local-path" src="https://github.com/user-attachments/assets/1bc2f695-59aa-4cbd-abdf-73e77a296f6e" />

### Why doesn’t deleting a model free up disk space?

This is to avoid re-downloading the model when redeploying. You need to clean it up manually.


### Why does each GPU have a llama-box process by default?

This process is the RPC server used for llama-box’s distributed inference. If you are sure that you do not need distributed inference with llama-box, you can disable the RPC server service by adding the `--disable-rpc-servers` parameter when running GPUStack.


### Backend Parameters

#### How can I know the purpose of the backend parameters?

**llama-box**：**https://github.com/gpustack/llama-box?tab=readme-ov-file#usage**

**vLLM**：**https://docs.vllm.ai/en/stable/serving/openai_compatible_server.html#vllm-serve**

#### How can I set the model’s context length?

**llama-box backend (GGUF models)**

GPUStack sets the default context length for models to 8K. You can customize the context length using the `--ctx-size` parameter, but it cannot exceed the model’s maximum context length:

<img width="560" alt="faq-model-context-length-llama-box" src="https://github.com/user-attachments/assets/ba840e74-f52d-4ae4-b9fc-e6cfcbfafaab" />


If editing, save the change and then recreate the model instance to take effect.

**vLLM backend (Safetensors models)**

GPUStack sets the default context length for models to 8K. You can customize the context length using the `--max-model-len` parameter, but it cannot exceed the model’s maximum context length:

<img width="559" alt="faq-model-context-length-vllm" src="https://github.com/user-attachments/assets/6e204d76-b43c-403c-ba1e-1073f12cef36" />


If editing, save the change and then recreate the model instance to take effect.

## Using Models

### How can I using the vision language models?

#### How can I resolve the error At most 1 image(s) may be provided in one request?

This is a limitation of vLLM. You can adjust the `--limit-mm-per-prompt` parameter in `Edit Model` → `Advanced` → `Backend Parameters` as needed. For example, `--limit-mm-per-prompt=image=4` means that it supports up to 4 images per inference request, see the details [here](https://docs.vllm.ai/en/latest/serving/openai_compatible_server.html#vllm-serve).

### How can I using the embedding models?

#### How can I set the normalization?

The llama-box backend (GGUF models) applies normalization to the embedding model by default.

The vLLM backend (Safetensors models) enables normalization through the following backend parameters:

```bash
--override-pooler-config={"normalize": true}
```

### How can I using the image generation models?

#### How can I set the parameters for the image generation model?

Please refer to: **https://docs.gpustack.ai/latest/tutorials/recommended-parameters-for-image-generation-models/**

### API

#### How can I view the API documentation?

Access the API documentation through the GPUStack URL and the `/docs` path, for example: `http://localhost/docs`.

#### How can I use the OpenAI-Compatible API?

Use the OpenAI-compatible API provided by GPUStack through its URL with the `/v1-openai` or `/v1` path, for example: `http://localhost/v1-openai` or `http://localhost/v1`.

## Integration

### How can I add models to Dify?

**Note**

- The name must match the model name deployed on GPUStack.
- The URL should not include the path and cannot be `localhost`, as `localhost` is limited to the container’s internal network. Ensure the URL is accessible from within the Dify container. You can test this by using `curl`.
- The API key is required.

![faq-dify-integration-add-model](https://github.com/user-attachments/assets/2998d72c-fb9f-4e19-90f3-74108d74ffc0)

![faq-dify-integration-system-model-settings](https://github.com/user-attachments/assets/a5058c12-e30f-479f-b46a-0da7a5916e1b)


### How can I add models to RAGFlow?

**Note**

- The name must match the model name deployed on GPUStack.
- The URL should not include the path and cannot be `localhost`, as `localhost` is limited to the container’s internal network. Ensure the URL is accessible from within the RAGFlow container. You can test this by using `curl`.
- The API key is required.

<img width="1016" alt="faq-ragflow-integration-add-model" src="https://github.com/user-attachments/assets/26289e81-8edf-49b8-bf65-1a635342abe5" />

<img width="1024" alt="faq-ragflow-integration-added-models" src="https://github.com/user-attachments/assets/592bf6bf-d596-4dac-bf6c-21eee2dae577" />

<img width="891" alt="faq-ragflow-integration-system-model-settings" src="https://github.com/user-attachments/assets/c73c8e0f-192d-4afd-ab86-431fb0aff7aa" />


## Architecture

### How can I learn about the architecture of GPUStack?

Please refer to: **https://docs.gpustack.ai/latest/architecture/**

## Scheduling

### How can I learn about the scheduling process of GPUStack?

Please refer to: **https://docs.gpustack.ai/latest/scheduler/**

## Managing GPUStack

### How can I manage the GPUStack service?

**Script Installation**

- Linux

Stop GPUStack:

```bash
sudo systemctl stop gpustack
```

Start GPUStack:

```bash
sudo systemctl start gpustack
```

Restart GPUStack:

```bash
sudo systemctl restart gpustack
```

- macOS

Stop GPUStack:

```bash
sudo launchctl bootout system /Library/LaunchDaemons/ai.gpustack.plist
```

Start GPUStack:

```bash
sudo launchctl bootstrap system /Library/LaunchDaemons/ai.gpustack.plist
```

Restart GPUStack:

```bash
sudo launchctl bootout system /Library/LaunchDaemons/ai.gpustack.plist
sudo launchctl bootstrap system /Library/LaunchDaemons/ai.gpustack.plist
```

- Windows

Run PowerShell as administrator (**avoid** using PowerShell ISE).

Stop GPUStack:

```powershell
Stop-Service -Name "GPUStack"
```

Start GPUStack:

```powershell
Start-Service -Name "GPUStack"
```

Restart GPUStack:

```powershell
Restart-Service -Name "GPUStack"
```

**Docker Installation**

Restart GPUStack container:

```bash
docker restart $GPUSTACK_CONTAINER_ID
```

### How do I use GPUStack behind a proxy?

**Script Installation**

- Linux & macOS

Create or edit `/etc/default/gpustack` and add the proxy configuration:

```bash
vim /etc/default/gpustack
```

```bash
http_proxy="http://username:password@proxy-server:port"
https_proxy="http://username:password@proxy-server:port"
all_proxy="socks5://username:password@proxy-server:port"
no_proxy="localhost,127.0.0.1,192.168.0.0/16,10.0.0.0/8"
```

Save and restart GPUStack:

```bash
systemctl restart gpustack
```

**Docker Installation**

Pass environment variables when running GPUStack:

```bash
docker run -e http_proxy="http://username:password@proxy-server:port" \
           -e https_proxy="http://username:password@proxy-server:port" \
           -e all_proxy="socks5://username:password@proxy-server:port" \
           -e no_proxy="localhost,127.0.0.1,192.168.0.0/16,10.0.0.0/8" \
           ……
```

### How can I view the default admin password?

**Script Installation**

View the default admin password on the server node:

- Linux & macOS

```bash
cat /var/lib/gpustack/initial_admin_password
```

- Windows

```powershell
Get-Content -Path (Join-Path -Path $env:APPDATA -ChildPath "gpustack\initial_admin_password") -Raw
```

**Docker Installation**

View the default admin password inside the server container:

```bash
docker exec -it $GPUSTACK_CONTAINER_ID cat /var/lib/gpustack/initial_admin_password
```

### How can I reset the admin password?

Run the reset command on the server node or inside the server container:

```shell
gpustack reset-admin-password
```

If the default port has been changed, specify the GPUStack URL using the `--server-url` parameter. It must be run locally on the server and accessed via `localhost`.

```bash
gpustack reset-admin-password --server-url http://localhost:9090
```

## Uninstallation

### How can I uninstall the GPUStack?

**Script Installation**

- Linux & macOS

```bash
sudo /var/lib/gpustack/uninstall.sh
```

- Windows

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; & "$env:APPDATA\gpustack\uninstall.ps1"
```

**Docker Installation**

```bash
docker rm -f $GPUSTACK_CONTAINER_ID
docker volume rm gpustack-data
docker volume rm gpustack-server-data
docker volume rm gpustack-worker-data
```

**pip Installation**

```bash
pip uninstall gpustack
rm -rf /var/lib/gpustack
```

