# Ops残作業チェックリスト — submit_ready=true 達成条件

作成: 2026-04-30 (subtask_094a)
対象: cmd_094 Post-PR-D Integration

---

## 概要

Engineering PR-A/B/C/D の全 main merge が完了した (2026-04-30 11:55 JST)。
しかし **Engineering PR 完了 ≠ submit_ready=true** である。
以下の殿管理作業・Ops 作業が完了するまで submit_ready=true の設定は禁止される。

---

## 残作業一覧

| ID | 項目 | Owner | 状態 | Blocking-for |
|---|---|---|---|---|
| G-006 | form_1_25 項目3/5 殿手書き記入 | 殿+行政書士 | WAITING_ON_LORD | submit_ready=true |
| G-010 | human_review_checklist.md 署名 | 殿 | WAITING_ON_LORD | submit_ready=true |
| HR-5-MANUAL | 宿泊分野協議会誓約書（殿・行政書士手書き作成） | 殿+行政書士 | WAITING_ON_LORD | submit_ready=true |
| HR-6-MANUAL | form_1_25 公式Word手書き記入（アプリ生成版は Phase C 実装予定） | 殿 | WAITING_ON_LORD | submit_ready=true |
| HR-1-SUPPORT | 委託証憑3点 オフライン準備（殿側） | 殿 | WAITING_ON_LORD_PREPARED_OFFLINE | submit_ready=true |
| EVIDENCE-1 | FORM_1_3 (健康診断書) 実 upload | Ops/殿 | NOT_STARTED | submit_ready=true |
| EVIDENCE-2 | FORM_1_3_BESSHI (受診者申告書) 実 upload | Ops/殿 | NOT_STARTED | submit_ready=true |
| EVIDENCE-3 | ACCOMMODATION_SKILL_PASS_CERTIFICATE (合格証明書) 実 upload | Ops/殿 | NOT_STARTED | submit_ready=true |

---

## 状態定義

| 状態 | 意味 |
|---|---|
| WAITING_ON_LORD | 殿または行政書士の手作業が必要。システム側では対応不可 |
| WAITING_ON_LORD_PREPARED_OFFLINE | 殿がオフラインで準備中。完了後 Ops に連絡 |
| NOT_STARTED | 未着手。殿または Ops が実際のファイルをアップロードする必要あり |
| DONE | 完了 |

---

## 完了後の手順

全項目が DONE になったら:

1. `exportPack` を再実行して最新 ZIP を生成
2. `audit` を実行して Gate 判定 (G-001〜G-010 全 PASS 確認)
3. submit_ready=true を設定
4. submit_bundle.zip を生成して申請提出

---

## 備考

- G-006/G-010 は殿管理のため Engineering 側では対応不可
- EVIDENCE-1/2/3 は実際の証憑ファイル upload が必要 (テストデータ不可)
- HR-1-SUPPORT の委託証憑は殿がオフラインで準備中 (2026-04-24 時点)
- Engineering 残課題ゼロ達成済み (cmd_076 完了 2026-04-26 14:25)
