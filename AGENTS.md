# AGENTS.md · dsh-typert-protocol

> Agent 进仓先读本文：项目定位、目录结构、门禁、红线与文档入口。人向说明在 [README.md](README.md)。

## 项目定位

`@deepseek-ai/dsh-typert-protocol` 的 pinned-source vendor 共享仓：只在构建期给 typert 生成器提供协议 TypeScript 声明源，运行期一律走 npm 协议包。各消费仓以 `packages/protocol` submodule 挂载本仓。

## 文档导航

- 人类入口与快速开始：[README.md](README.md)
- 当前状态与手册：[docs/wiki/index.md](docs/wiki/index.md)
- 需求与迭代跟踪：[docs/issues/AGENTS.md](docs/issues/AGENTS.md)
- 版本变更记录：[CHANGELOG.md](CHANGELOG.md)

## 目录结构

```text
dsh-typert-protocol/
├── src/            # 协议声明源（从上游 monorepo 同步）
├── scripts/        # vendor-protocol.mjs 同步脚本
├── tests/          # protocol-vendor.spec.ts 自守护栏
├── lib/            # 无产物（本仓不 build）
└── docs/           # 项目文档（issues / wiki）
```

## 校验命令

```bash
pnpm test
DSH_CHECKOUT=<DSH checkout 路径> node scripts/vendor-protocol.mjs --check
```

## 红线

- 版本号必须带 `-vendor.N` 后缀，`private: true`。
- 不添加 build/prepare 脚本，不产出 `lib/`；保持官方 exports 形态且无 `./typert` 导出面。
- 同步上游时从 DSH checkout 的 `packages/typert/protocol/src/` 拷源码，不从 npm 包取。
