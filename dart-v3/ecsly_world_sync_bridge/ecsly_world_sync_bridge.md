# ecsly_world_sync_bridge

**Tag**: ecs, multiplayer, synchronization, serialization

## 简介

Live World-to-delta bridge for ecsly worlds: diffs ecsly_serialization world captures into ecsly_world_sync ComponentDeltas at flush boundaries, and schedules anti-entropy sessions over the foundation's mesh transport — the convergence session core owns the wire, the delta planning, and the compaction policy (ADR 0004). Merge semantics stay in the convergence kernel.

## 官网

- 主页: https://github.com/Arenukvern/ecsly/tree/main/plugins/ecsly_world_sync_bridge
- 源码仓库: https://github.com/Arenukvern/ecsly
- 问题追踪: https://github.com/Arenukvern/ecsly/issues
- pub.dev: https://pub.dev/packages/ecsly_world_sync_bridge

## 历史版本号

- 0.2.1 (2026-11-20)
- 0.1.0 (2026-11-07)

## 获取地址

- pub.dev: https://pub.dev/packages/ecsly_world_sync_bridge
- pub 安装: `dart pub add ecsly_world_sync_bridge`
- Flutter 安装: `flutter pub add ecsly_world_sync_bridge`
- 最新版本: 0.2.1
- 最新版归档: https://pub.dev/api/archives/ecsly_world_sync_bridge-0.2.1.tar.gz
- 版本锁定: `ecsly_world_sync_bridge: ^0.2.1`
- 中央仓库: https://pub.dev/
