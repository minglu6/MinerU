# MinerU 并发配置说明

## 概述

MinerU 支持多种并发和并行处理方式，可以根据硬件资源和处理需求进行灵活配置。

---

## 1. 多GPU并行处理 (LitServe方案)

### 配置位置
`projects/multi_gpu/` (注意: 此方案尚未兼容2.0版本)

### 服务端配置

```python
server = ls.LitServer(
    MinerUAPI(output_dir='/tmp'),
    accelerator='cuda',          # 启用GPU加速
    devices='auto',              # 'auto' 使用所有可用GPU
    workers_per_device=1,        # 每个GPU启动的工作实例数
    timeout=False                # 禁用超时限制
)
```

**关键参数:**
- `devices`:
  - `'auto'`: 自动使用所有GPU
  - `1` 或 `2`: 指定使用的GPU数量
  - `[0, 1]`: 指定具体使用哪些GPU

- `workers_per_device`: **每GPU并发数**
  - 默认值: `1`
  - 建议值: `1` (避免显存溢出)
  - 每个GPU同时处理的任务数

### 客户端并发配置

**配置位置:** `projects/multi_gpu/client.py:35`

```python
n_jobs = np.clip(len(files), 1, 8)  # 并发线程数
results = Parallel(n_jobs, prefer='threads', verbose=10)(
    delayed(do_parse)(p) for p in files
)
```

**并发限制:**
- **最大客户端并发数: 8**
- 实际并发数会根据文件数量自动调整 (1-8之间)
- 使用 `joblib.Parallel` 实现多线程并发

**计算公式:**
```
实际并发数 = min(文件数量, 8)
```

---

## 2. SGLang VLM模式并发

### 2.1 数据并行模式 (Data Parallel)

适用于: **多张大显存GPU (24GB+)**

```bash
mineru-sglang-server --dp 2
```

**配置说明:**
- `--dp N`: 数据并行度，N表示使用N个GPU
- **效果**: 提高整体吞吐量
- **显存要求**: 每张GPU ≥ 24GB
- **推荐场景**: 批量处理大量文档

### 2.2 张量并行模式 (Tensor Parallel)

适用于: **多张中等显存GPU (12GB-16GB)**

```bash
# 12GB/16GB显存
mineru-sglang-server --tp 2

# 11GB显存 (需额外降低KV cache)
mineru-sglang-server --tp 2 --mem-fraction-static 0.7
```

**配置说明:**
- `--tp N`: 张量并行度，将模型分片到N个GPU
- `--mem-fraction-static`: KV缓存内存占比 (0-1)
- **效果**: 降低单GPU显存需求
- **推荐场景**: 显存不足但有多张GPU

### 2.3 混合并行

```bash
# 4张24GB GPU: TP=2, DP=2
mineru-sglang-server --tp 2 --dp 2
```

### 2.4 性能优化选项

```bash
# 启用torch.compile加速 (约15%性能提升)
mineru-sglang-server --enable-torch-compile
```

**SGLang官方文档:** https://docs.sglang.ai/backend/server_arguments.html

---

## 3. Pipeline模式批处理配置

### 3.1 环境变量配置

```bash
# 最小批处理推理大小 (默认100)
export MINERU_MIN_BATCH_INFERENCE_SIZE=100
```

**配置位置:** `mineru/backend/pipeline/pipeline_analyze.py:80`

### 3.2 各模块批处理大小

#### 公式识别 (MFR)
**配置位置:** `mineru/backend/pipeline/batch_analyze.py:60`

```python
batch_size = self.batch_ratio * MFR_BASE_BATCH_SIZE
```

- `MFR_BASE_BATCH_SIZE`: 基础批处理大小
- `batch_ratio`: 批处理倍率系数

#### OCR文本检测
**配置位置:** `mineru/backend/pipeline/batch_analyze.py:173`

```python
batch_size = min(len(batch_images), self.batch_ratio * 16)
```

- **最大批处理大小:** `batch_ratio * 16`
- 动态调整: 不超过实际图片数量

#### 公式检测 (MFD)
**配置位置:** `mineru/model/mfd/yolo_v8.py:44`

```python
batch_size: int = 4  # 固定批处理大小
```

---

## 4. 并发能力总结

### 4.1 硬件配置推荐

| GPU配置 | 推荐模式 | 并发参数 | 预期吞吐量 |
|---------|---------|---------|-----------|
| 1x 4090 (24GB) | VLM-SGLang | 默认 | 10,000+ tokens/s |
| 2x 4090 (24GB) | VLM-SGLang | `--dp 2` | ~20,000 tokens/s |
| 2x 3090 (12GB) | VLM-SGLang | `--tp 2` | ~8,000 tokens/s |
| 4x 4090 (24GB) | VLM-SGLang | `--tp 2 --dp 2` | ~30,000 tokens/s |
| 多GPU (任意) | LitServe | `devices='auto'`, `workers_per_device=1` | 根据GPU数量线性扩展 |

### 4.2 客户端并发限制

| 场景 | 最大并发数 | 配置位置 |
|------|-----------|---------|
| LitServe客户端 | 8 | `projects/multi_gpu/client.py:35` |
| 直接API调用 | 无硬性限制 | 受限于服务端资源 |

### 4.3 批处理配置

| 模块 | 批处理大小 | 配置方式 |
|------|-----------|---------|
| Pipeline推理 | 100 (默认) | 环境变量 `MINERU_MIN_BATCH_INFERENCE_SIZE` |
| OCR检测 | `batch_ratio * 16` | 代码内部计算 |
| 公式检测 | 4 (固定) | 代码固定值 |
| 公式识别 | `batch_ratio * MFR_BASE_BATCH_SIZE` | 代码内部计算 |

---

## 5. 性能调优建议

### 5.1 显存优化

**低显存GPU (11GB):**
```bash
mineru-sglang-server --tp 2 --mem-fraction-static 0.7
```

**中等显存GPU (12-16GB):**
```bash
mineru-sglang-server --tp 2
```

**大显存GPU (24GB+):**
```bash
# 单卡
mineru-sglang-server

# 多卡数据并行
mineru-sglang-server --dp 2
```

### 5.2 吞吐量优化

1. **启用编译加速:**
   ```bash
   mineru-sglang-server --enable-torch-compile
   ```

2. **调整批处理大小:**
   ```bash
   export MINERU_MIN_BATCH_INFERENCE_SIZE=200  # 根据显存调整
   ```

3. **多GPU并行:**
   ```bash
   # 数据并行提升吞吐
   mineru-sglang-server --dp 4
   ```

### 5.3 延迟优化

1. **减少批处理延迟:**
   ```bash
   export MINERU_MIN_BATCH_INFERENCE_SIZE=50  # 降低批处理等待时间
   ```

2. **使用张量并行:**
   ```bash
   mineru-sglang-server --tp 2  # 分布式推理降低单次推理时间
   ```

---

## 6. 注意事项

### 6.1 兼容性

- **LitServe多GPU方案**: 尚未兼容MinerU 2.0版本
- 建议使用SGLang方案进行多GPU部署

### 6.2 资源管理

1. **避免显存溢出:**
   - 每个GPU只启动1个worker (`workers_per_device=1`)
   - 合理设置批处理大小
   - 监控显存使用情况

2. **CPU并发:**
   - LitServe客户端最大8线程
   - 根据CPU核心数合理设置

3. **网络带宽:**
   - 批量处理时注意网络传输瓶颈
   - 建议本地部署降低网络延迟

### 6.3 最佳实践

1. **生产环境推荐:**
   ```bash
   # 4张4090 GPU配置
   mineru-sglang-server --dp 4 --enable-torch-compile
   ```

2. **开发测试推荐:**
   ```bash
   # 单卡配置
   mineru-sglang-server
   ```

3. **低资源环境:**
   ```bash
   # Pipeline模式 + 小批处理
   export MINERU_MIN_BATCH_INFERENCE_SIZE=50
   mineru -p input.pdf -o output/ -b pipeline
   ```

---

## 7. 相关文档

- SGLang官方文档: https://docs.sglang.ai/
- MinerU完整文档: https://github.com/opendatalab/MinerU
- LitServe文档: https://lightning.ai/docs/litserve

---

## 总结

**项目中明确提及的最大并发配置:**

1. **客户端并发**: 8 (LitServe方案硬编码限制)
2. **GPU并发**: 无硬性限制，取决于硬件
   - 数据并行 `--dp`: 可配置任意GPU数量
   - 张量并行 `--tp`: 可配置任意GPU数量
3. **Worker并发**: 1 (每GPU推荐值)
4. **批处理大小**:
   - Pipeline: 100 (默认，可配置)
   - OCR: `batch_ratio * 16`
   - 公式检测: 4

**性能极限参考:**
- 单卡4090: 10,000+ tokens/s
- 理论上通过数据并行可线性扩展
