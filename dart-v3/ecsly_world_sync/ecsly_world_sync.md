# ecsly_world_sync

**Tag**: ecs, multiplayer, synchronization, crdt, state-management

## 简介

World-sync plugin for ecsly worlds: converts world event-channel events and component deltas into convergence-kernel ops, and folds remote ops back into a world-state projection. Consumes the convergence kernel (ADR 0011) and the shared anti-entropy session core (ADR 0004); merge strategy and compaction policy are chosen here, never hand-rolled.

## 官网

- 主页: https://github.com/Arenukvern/ecsly/tree/main/plugins/ecsly_world_sync
- 源码仓库: https://github.com/Arenukvern/ecsly
- 问题追踪: https://github.com/Arenukvern/ecsly/issues
- pub.dev: https://pub.dev/packages/ecsly_world_sync

## 历史版本号

- 0.2.0 (2026-11-20)
- 0.1.0 (2026-11-07)

## 获取地址

- pub.dev: https://pub.dev/packages/ecsly_world_sync
- pub 安装: `dart pub add ecsly_world_sync`
- Flutter 安装: `flutter pub add ecsly_world_sync`
- 最新版本: 0.2.0
- 最新版归档: https://pub.dev/api/archives/ecsly_world_sync-0.2.0.tar.gz
- 版本锁定: `ecsly_world_sync: ^0.2.0`
- 中央仓库: https://pub.dev/
