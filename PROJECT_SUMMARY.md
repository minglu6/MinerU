# MinerU 项目简介

## 项目概述

**MinerU** 是一个高性能的PDF文档转Markdown工具，由 OpenDataLab 开源。项目前身为 `magic-pdf`，在2.0版本中进行了全面重构升级。

- **项目地址**: https://github.com/opendatalab/MinerU
- **官方网站**: https://mineru.net/
- **许可证**: AGPL-3.0
- **当前版本**: 2.0.x

## 核心功能

MinerU 主要用于将 PDF 文档高质量地转换为 Markdown 格式，支持：

- **PDF文档解析**: 自动识别文档布局、文本、图片、表格、公式等元素
- **多语言文本识别**: 支持中文、英文、日文、繁体中文及手写文字识别
- **表格结构识别**: 精确识别复杂表格结构并转换为Markdown格式
- **数学公式识别**: 支持LaTeX格式的数学公式识别
- **阅读顺序排序**: 智能识别文档的自然阅读顺序
- **图片处理**: 支持PDF、PNG、JPG、JPEG等格式

## 技术架构

### 后端模式

MinerU 2.0 支持多种解析后端：

1. **pipeline**: 传统流水线模式，使用多个专用模型协同工作
   - 布局检测: DocLayout YOLO
   - OCR识别: PaddleOCR (支持PPOCRv4/v5)
   - 表格识别: RapidTable
   - 公式识别: UnimerNet
   - 阅读顺序: XYCut / LayoutReader

2. **vlm-transformers**: 使用视觉语言模型(VLM)的Transformers实现
3. **vlm-sglang-engine**: 使用SGLang引擎加速的VLM模式
4. **vlm-sglang-client**: VLM的客户端模式

### 核心模型

MinerU 2.0 集成了最新的小参数高性能多模态文档解析模型：

- **参数量**: <1B (小于10亿参数)
- **性能**: 解析精度超越传统72B级别的VLM模型
- **推理速度**: 在单张NVIDIA 4090上可达 10,000+ tokens/s
- **多功能集成**: 单一模型覆盖多语言识别、手写识别、布局分析、表格解析、公式识别、阅读顺序排序等核心任务

### 项目结构

```
mineru/
├── backend/          # 后端处理引擎
├── cli/              # 命令行接口
│   ├── client.py    # 主命令行客户端
│   ├── models_download.py  # 模型下载工具
│   └── vlm_sglang_server.py  # SGLang服务器
├── model/            # AI模型集合
│   ├── layout/      # 布局检测模型
│   ├── ocr/         # OCR识别模型
│   ├── table/       # 表格识别模型
│   ├── mfr/         # 公式识别模型 (UnimerNet)
│   ├── mfd/         # 公式检测模型
│   ├── reading_order/  # 阅读顺序模型
│   ├── vlm_hf_model/   # VLM HuggingFace模型
│   └── vlm_sglang_model/  # VLM SGLang模型
├── data/             # 数据处理模块
├── utils/            # 工具函数
└── resources/        # 资源文件
```

## 技术特点

### 2.0 版本重大改进

1. **架构升级**
   - 移除第三方依赖限制（完全移除pymupdf依赖）
   - 采用更开放、合规的开源方向
   - 简化代码结构，删除数千行冗余代码

2. **易用性提升**
   - 开箱即用，无需手动编辑配置文件
   - 大部分参数可通过命令行或API直接设置
   - 自动模型下载和更新机制
   - 支持完全离线部署

3. **标准化输出**
   - 采用统一的 `middle_json` 中间格式
   - 兼容基于此格式的大多数二次开发场景
   - 确保生态系统业务无缝迁移

4. **性能优化**
   - 通过SGLang加速实现高速推理
   - 支持多GPU并行处理
   - 优化内存使用和处理速度

## 使用方式

### 命令行工具

```bash
# 基本用法
mineru -p <input_path> -o <output_dir>

# 指定后端
mineru -p input.pdf -o output/ -b pipeline

# 指定解析方法
mineru -p input.pdf -o output/ -m ocr

# 查看版本
mineru --version
```

### 模型管理

```bash
# 下载模型
mineru-models-download

# 启动SGLang服务器
mineru-sglang-server
```

### Python API

项目支持通过Python API进行集成，可在代码中直接调用解析功能。

## 应用场景

- **文档数字化**: 将纸质文档扫描后的PDF转换为可编辑的Markdown格式
- **知识库构建**: 批量处理PDF文档构建知识库
- **学术论文处理**: 保留公式和表格的学术文档转换
- **档案数字化**: 历史文档、手写文档的数字化处理
- **数据提取**: 从PDF中提取结构化数据
- **内容迁移**: 将PDF内容迁移到现代文档系统

## 依赖技术栈

### 核心依赖
- Python: 3.10 - 3.13
- PyTorch: >=2.6.0
- Transformers: >=4.51.1
- PaddleOCR (通过pytorch实现)
- Ultralytics: YOLO框架
- SGLang: 高性能推理引擎

### 可选依赖
- pipeline: 传统流水线模式所需依赖
- vlm: 视觉语言模型所需依赖
- sglang: SGLang加速引擎
- core: vlm + pipeline
- all: 完整功能包

## 项目特色

1. **高精度**: 使用最新的深度学习模型，识别准确率高
2. **高性能**: 支持GPU加速，处理速度快
3. **易部署**: 支持Docker部署、离线部署等多种方式
4. **易扩展**: 模块化设计，便于二次开发
5. **多后端**: 可根据需求选择不同的解析后端
6. **开源友好**: AGPL-3.0协议，活跃的社区支持

## 在线体验

项目提供多个在线演示平台：
- OpenDataLab: https://mineru.net/OpenSourceTools/Extractor
- HuggingFace: https://huggingface.co/spaces/opendatalab/MinerU
- ModelScope: https://www.modelscope.cn/studios/OpenDataLab/MinerU
- VLM Demo: https://huggingface.co/spaces/opendatalab/mineru2

## 相关项目

- **PDF-Extract-Kit**: 高质量PDF提取工具包
- **MinerU Desktop**: 桌面版应用，无需编程即可使用

## 社区支持

- GitHub Issues: 问题反馈和功能请求
- Discord: 国际社区交流
- WeChat: 中文社区交流
- Colab: 在线体验笔记本

## 版本历史

- **2.0.6** (2025-01-20): 修复VLM模式的解析中断问题
- **2.0.5** (2025-01-17): 修复sglang-client模式的依赖问题
- **2.0.3** (2025-01-15): 修复配置文件和sglang兼容性问题
- **2.0.0** (2025-01-13): 全面重构，架构升级，新增高性能VLM模型

## 总结

MinerU 是一个功能强大、性能卓越的PDF文档解析工具，特别适合需要高质量文档转换的场景。2.0版本通过架构重构和模型升级，在易用性、性能和准确性方面都有显著提升，是构建文档处理系统的优秀选择。
