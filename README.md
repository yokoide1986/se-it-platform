---
marp: true
paginate: true
theme: default
---

# システムズエンジニアリングを支えるデジタルエンジニアリング基盤

調査結果（構成レビュー版）

---

# 調査の目的と背景

## 背景

- システムの複雑化
- ソフトウェア比率の増加
- MBSE活用の拡大
- データ連携の重要性向上

## 調査目的

- デジタルエンジニアリング基盤の全体像を整理
- 主要ツール・技術動向を把握
- 今後の導入検討材料とする

---

# システムズエンジニアリングの概要

## システムズエンジニアリングとは

- システム全体を俯瞰して設計・管理する手法
- 要求から検証までを一貫して管理
- 複雑なシステム開発において重要

## 調査内容

- システムズエンジニアリング適用ガイドラインを踏まえて整理
- Vプロセスと情報管理の観点を調査

---

# デジタルエンジニアリングとは

## 定義

- システムライフサイクル全体をデジタルデータで管理
- モデル中心の開発・運用を実現

## キーワード

- MBSE
- Digital Thread
- Digital Twin
- Single Source of Truth

---

# デジタルエンジニアリング基盤の全体像

```text
要求管理
 ↓
MBSE
 ↓
PLM/PDM
 ↓
シミュレーション
 ↓
DevSecOps

      ↑
Knowledge Graph
 (Neo4j等)
```

## 期待効果

- 情報の一元管理
- デジタルスレッド実現
- 変更影響分析の高度化

---

# 要求管理基盤

## 主な役割

- 要求定義
- 要求変更管理
- レビュー管理
- トレーサビリティ管理

## 主な製品

- IBM DOORS Next
- Jama Connect
- Polarion ALM

---

# MBSE基盤

## 主な役割

- システム構造の可視化
- モデルベース設計
- 影響分析

## 主要技術

- SysML
- SysML v2
- UAF

## 主な製品

- Cameo Systems Modeler
- Enterprise Architect
- Capella

---

# データ管理基盤（PLM/PDM）

## 主な役割

- 成果物管理
- 構成管理
- バージョン管理
- 変更管理

## 主な製品

- Teamcenter
- Windchill
- 3DEXPERIENCE

---

# シミュレーション環境

## 主な役割

- フロントローディング
- 仮想検証
- 品質向上

## 主な製品

- MATLAB / Simulink
- Simcenter
- Ansys

---

# DevSecOps基盤

## 主な役割

- ソフトウェア構成管理
- CI/CD
- 自動試験
- セキュリティ統合

## 主な製品

- GitHub Enterprise
- GitLab
- Azure DevOps

---

# データ連携・デジタルスレッド基盤

## 主な役割

- ツール間接続
- データ統合
- デジタルスレッド構築

## 主な技術

- OSLC
- REST API
- FMI

---

# Knowledge Graph基盤

## 主な役割

- 要求・設計・試験情報の関連付け
- 設計知識の蓄積
- 変更影響分析
- 知識ネットワーク構築

## 主な技術・製品

- Neo4j
- RDF
- Graph Database
- Semantic Web

---

# 先進企業の動向

## 調査方針

- 社内事例は適用ガイドラインを参照
- 社外事例を中心に調査

## 対象企業

### 航空宇宙

- NASA
- Airbus
- Boeing

### 防衛

- Lockheed Martin
- BAE Systems

### 自動車

- Toyota
- BMW
- Volvo

---

# IT基盤導入ロードマップ案

| Phase | 内容 |
|---------|---------|
| Phase1 | 要求管理整備 |
| Phase2 | MBSE導入 |
| Phase3 | PLM統合 |
| Phase4 | デジタルスレッド実現 |
| Phase5 | Knowledge Graph活用 |

---

# まとめ・提言

## 調査結果

- 要求管理が出発点
- MBSEが設計の中核
- PLMによる統合管理が必要
- データ連携が重要
- Digital Threadの実現が重要
- Knowledge Graphが今後の有力技術

## 次ステップ

- 現状業務分析
- ツール比較評価
- 先進事例調査
- 導入ロードマップ策定
