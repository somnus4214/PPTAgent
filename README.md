# PPTAgent：超越文字转幻灯片的演示文稿生成与评估系统

<p align="center">
  📄 <a href="https://arxiv.org/abs/2501.03936" target="_blank">论文</a> &nbsp; | &nbsp;
  🤗 <a href="https://huggingface.co/datasets/Forceless/Zenodo10K" target="_blank">数据集</a> &nbsp; | &nbsp;
  📝 <a href="./DOC.md" target="_blank">详细文档</a> &nbsp; | &nbsp;
  🙏 <a href="#引用-" target="_blank">引用</a>
</p>

PPTAgent 是一套创新的演示文稿自动生成系统，可从文档内容中自动生成高质量幻灯片。系统借鉴人类制作演示文稿的工作流程，采用两阶段处理流程，在整体质量上实现了显著提升。同时，本项目还提供 **PPTEval** 评估框架，从多个维度对生成的演示文稿进行全面评估。

> [!TIP]
> 🚀 推荐使用预构建的 Docker 镜像快速上手 —— [查看 Docker 使用说明](DOC.md/#docker-)

## 演示视频 🎥

https://github.com/user-attachments/assets/c3935a98-4d2b-4c46-9b36-e7c598d14863

## 核心特性 ✨

- **动态内容生成**：自动创建图文并茂、排版协调的幻灯片
- **智能参考学习**：无需人工标注，直接从现有演示文稿中学习版式风格
- **多维质量评估**：通过多项指标对生成结果进行全面质量评价

## 案例展示 💡

- #### [iPhone 16 Pro](https://www.apple.com/iphone-16-pro/)

<div style="display: flex; flex-wrap: wrap; gap: 10px;">
  <img src="resource/iphone16pro/0001.jpg" alt="幻灯片1" width="200"/>
  <img src="resource/iphone16pro/0002.jpg" alt="幻灯片2" width="200"/>
  <img src="resource/iphone16pro/0003.jpg" alt="幻灯片3" width="200"/>
  <img src="resource/iphone16pro/0004.jpg" alt="幻灯片4" width="200"/>
  <img src="resource/iphone16pro/0005.jpg" alt="幻灯片5" width="200"/>
  <img src="resource/iphone16pro/0006.jpg" alt="幻灯片6" width="200"/>
  <img src="resource/iphone16pro/0007.jpg" alt="幻灯片7" width="200"/>
</div>

- #### [构建高效智能体](https://www.anthropic.com/research/building-effective-agents)

<div style="display: flex; flex-wrap: wrap; gap: 10px;">
  <img src="resource/build_effective_agents/0001.jpg" alt="幻灯片1" width="200"/>
  <img src="resource/build_effective_agents/0002.jpg" alt="幻灯片2" width="200"/>
  <img src="resource/build_effective_agents/0003.jpg" alt="幻灯片3" width="200"/>
  <img src="resource/build_effective_agents/0004.jpg" alt="幻灯片4" width="200"/>
  <img src="resource/build_effective_agents/0005.jpg" alt="幻灯片5" width="200"/>
  <img src="resource/build_effective_agents/0006.jpg" alt="幻灯片6" width="200"/>
  <img src="resource/build_effective_agents/0007.jpg" alt="幻灯片7" width="200"/>
  <img src="resource/build_effective_agents/0008.jpg" alt="幻灯片8" width="200"/>
  <img src="resource/build_effective_agents/0009.jpg" alt="幻灯片9" width="200"/>
  <img src="resource/build_effective_agents/0010.jpg" alt="幻灯片10" width="200"/>
</div>

## PPTAgent 工作原理 🤖

PPTAgent 采用两阶段处理流程：

1. **分析阶段**：从参考演示文稿中提取并学习版式规律与视觉风格
2. **生成阶段**：构建结构化内容大纲，逐页生成视觉风格统一的幻灯片

系统整体工作流程如下图所示：

![PPTAgent 工作流程](resource/fig2.jpg)

## PPTEval 评估框架 ⚖️

PPTEval 从以下三个维度对演示文稿进行评估：

- **内容（Content）**：检验幻灯片内容的准确性与相关性
- **设计（Design）**：评估视觉美观度与风格一致性
- **连贯性（Coherence）**：确保幻灯片逻辑流程的顺畅性

PPTEval 工作流程如下图所示：

<p align="center">
<img src="resource/fig3.jpg" alt="PPTEval 工作流程" style="width:70%;"/>
</p>

## 快速开始 🚀

> [!NOTE]
> 使用远程服务器时，请确保已转发 `8088` 和 `9297` 两个端口。

### 环境要求 🔬

| 类别 | 详细要求 |
|------|----------|
| **推荐大语言模型** | 语言模型：70B 以上参数（推荐 Qwen2.5-72B-Instruct，不建议使用推理模型）|
| | 视觉模型：7B 以上参数（推荐 Qwen2-VL-7B-Instruct）|
| | 文本嵌入模型：text-embedding-3-small / bge-m3 或其他同类模型 |
| **系统要求** | 已在 Linux 和 macOS 上测试，**不支持 Windows** |
| | 最低 8GB 内存，推荐支持 CUDA 或 MPS 以加速演示文稿分析 |
| **依赖项** | Python 3.11+、LibreOffice、Chrome、poppler-utils（conda: poppler）、NodeJS 等 |

部分推荐模板可在 [templates](resource/templates/) 目录中找到，更多详细建议请参考 [最佳实践](BESTPRACTICE.md)。

### Docker 部署 🐳

```bash
# 国内用户可使用 Docker 代理
# docker pull dockerproxy.net/forceless/pptagent:latest
docker pull forceless/pptagent:latest

# 将主目录挂载至 /root 以支持模型缓存
docker run -dt --gpus all --ipc=host --name pptagent \
  -e OPENAI_API_KEY=$OPENAI_API_KEY \
  -p 9297:9297 \
  -p 8088:8088 \
  -v $HOME:/root \
  forceless/pptagent

# 设置 -e PULL=True 可拉取仓库最新更新
# 末尾追加 /bin/fish 可覆盖默认启动命令
```

容器启动后会自动运行 [launch.sh](docker/launch.sh) 以启动后端服务。查看运行日志：

```bash
docker logs -f pptagent
```

### 本地运行 💻

#### 安装

```bash
pip install git+https://github.com/icip-cas/PPTAgent.git
```

#### 通过 WebUI 生成

1. **启动后端**

   在 `pptagent_ui/backend.py` 中初始化所需模型：

   ```python
   language_model = AsyncLLM(
       model="Qwen2.5-72B-Instruct",
       api_base="http://localhost:7812/v1"
   )
   vision_model = AsyncLLM(model="gpt-4o-2024-08-06")
   text_embedder = AsyncLLM(model="text-embedding-3-small")
   ```

   或通过环境变量配置：

   ```bash
   export OPENAI_API_KEY="your_key"
   export API_BASE="http://your_service_provider/v1"
   export LANGUAGE_MODEL="Qwen2.5-72B-Instruct-GPTQ-Int4"
   export VISION_MODEL="gpt-4o-2024-08-06"
   export TEXT_MODEL="text-embedding-3-small"
   ```

2. **启动前端**

   > 注意：后端 API 端点在 `pptagent_ui/vue.config.js` 中配置。

   ```bash
   cd pptagent_ui
   npm install
   npm run serve
   ```

#### 通过代码调用生成

请参考 `pptagent_ui/backend.py` 中的 `ppt_gen` 函数以及 `test/test_pptgen.py` 获取详细用法。

## 项目结构 📂

```
PPTAgent/
├── presentation/          # PowerPoint 文件解析
├── document/              # Markdown 文档组织
├── pptagent/
│   ├── apis.py            # API 接口与代码执行器
│   ├── agent.py           # Agent 与 AsyncAgent 定义
│   ├── llms.py            # LLM 与 AsyncLLM 定义
│   ├── induct.py          # 演示文稿分析（第一阶段）
│   ├── pptgen.py          # 演示文稿生成（第二阶段）
├── pptagent_ui/           # PPTAgent 图形界面
│   ├── src/               # 前端源代码
│   └── backend.py         # 后端服务
├── roles/                 # PPTAgent 角色定义
└── prompts/               # 系统提示词
```

## 进阶指南 ☝️

### 最佳实践 💪

详见 [BESTPRACTICE.md](BESTPRACTICE.md)。

### 参与贡献 💛

欢迎以下形式的贡献：

- **Issues**：提交 Bug 报告、功能需求或疑问
- **Pull Requests**：改进代码、更新文档或修复问题
- **Discussions**：分享您的想法与使用经验

### 实验复现 🧪

请切换至 [experiment](https://github.com/icip-cas/PPTAgent/tree/experiment) 分支，以复现实验及评估结果。

## 引用 🙏

如果本项目对您有所帮助，请使用以下方式进行引用：

```bibtex
@article{zheng2025pptagent,
  title={PPTAgent: Generating and Evaluating Presentations Beyond Text-to-Slides},
  author={Zheng, Hao and Guan, Xinyan and Kong, Hao and Zheng, Jia and Zhou, Weixiang and Lin, Hongyu and Lu, Yaojie and He, Ben and Han, Xianpei and Sun, Le},
  journal={arXiv preprint arXiv:2501.03936},
  year={2025}
}
```

[![Star History Chart](https://api.star-history.com/svg?repos=icip-cas/PPTAgent&type=Date)](https://star-history.com/#icip-cas/PPTAgent&Date)
