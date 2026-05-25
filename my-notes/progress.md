# My Learning Progress

## Phase 0: Setup & Tooling

### ✅ Lesson 01: Dev Environment
- **Date:** 2026-05-25
- **Key Takeaways:**
  - AI 环境栈分四层：系统基础 → 包管理器 → 语言运行时 → AI/ML 库
  - uv 比 pip 快 10~100 倍（Rust 编写）
  - `torch.cuda.is_available()` 是验证 GPU 可用性的唯一可靠方法
- **Environment:**
  - Python 3.13.12 + PyTorch 2.6.0+cu124
  - uv 0.11.16
  - 无 NVIDIA GPU（CPU 训练模式）

### ✅ Lesson 02: Git & Collaboration
- **Date:** 2026-05-25
- **Key Takeaways:**
  - 工作流：add → commit → push（先暂存、再快照、再推送）
  - 分支是实验的安全区，`git checkout -b` 创建+切换
  - .gitignore 排除模型权重（.pt, .pth, .safetensors）
  - 本课程只需 5 个命令：clone, add+commit, push, checkout -b, log --oneline
