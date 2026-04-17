# GZ Vue Pages

这是故障建模平台的公开 Pages 版本仓库，只保留前端运行所需代码与示例模型包。

## 在线运行

仓库启用 GitHub Pages 后，可直接通过 Pages 地址访问平台界面。

## 包含内容

- `src/` 前端页面与运行时逻辑
- `public/model-packages/` 可直接导入的示例模型包
- `public/legacy/` 历史参考页面
- `.github/workflows/deploy-pages.yml` GitHub Pages 自动部署工作流

## 不包含内容

- `docs/superpowers/` 设计与计划文档
- `tests/` 测试代码
- `model-authoring/` 作者态拆分文件
- `tools/python_model_runner/` 本地 Python 后端
- 本地 IDE / Agent 配置文件

## 本地启动

```bash
npm install
npm run dev
```

## 构建

```bash
npm run build
```

## Pages 说明

GitHub Pages 只能托管静态前端。

- 画布建模、导入模型包、子系统分层、示波器和前端交互可以直接使用
- 依赖本地 Python Runner 的后端执行模式无法在 Pages 上直接运行
- 当前公开版会保留前端的 `mock` 执行降级路径，便于在线演示界面和建模流程
