# tom_core_pqc

**Tag**: web, ui, security, tooling

## 简介

Post-quantum device signatures for Tom servers: ML-DSA-65 and the composite ML-DSA-65 + Ed25519 (RFC 10073), registered with tom_crypto's TomSignatures so tom_core_server's device-key sign-in and signed requests accept them; and the composite key with ML-KEM-768 + X25519 one-time keys as the algorithm of a Tom server's identity key. tom_pqc compiles its C code through a build hook, so a program using this package is built with `dart build cli`.

## 官网

- 主页: https://github.com/al-the-bear/tom_core_extensions/tree/main/tom_core_pqc
- 源码仓库: https://github.com/al-the-bear/tom_core_extensions
- pub.dev: https://pub.dev/packages/tom_core_pqc

## 历史版本号

- 0.3.0 (2026-12-17)
- 0.2.0 (2026-12-17)
- 0.1.0 (2026-12-16)

## 获取地址

- pub.dev: https://pub.dev/packages/tom_core_pqc
- pub 安装: `dart pub add tom_core_pqc`
- Flutter 安装: `flutter pub add tom_core_pqc`
- 最新版本: 0.3.0
- 最新版归档: https://pub.dev/api/archives/tom_core_pqc-0.3.0.tar.gz
- 版本锁定: `tom_core_pqc: ^0.3.0`
- 中央仓库: https://pub.dev/
