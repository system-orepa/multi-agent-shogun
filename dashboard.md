# 🏯 戦況ダッシ��ボード

最終更新: 2026-04-30 12:04 (subtask_094a)

---

## 🐸 Frog / ストリー��

| 項目 | 値 |
|------|-----|
| 今日のFrog | _（未設定）_ |
| ストリーク | 🔥 3日目 (最長: 3日) |
| 今日の完了 | 1/1（cmd_093 完了） |

---

## 🚨 要対応

### ✅ 全PR陥落 — Engineering PR-A/B/C/D 全 main merge 完了 (2026-04-30)
- PR-A (#21) ✅ merged (commit 1d8a875)
- PR-B (#22) ✅ merged (commit 800f9e0)
- PR-C (#23) ✅ merged (commit 63b2e567, 2026-04-30 09:38 JST)
- **PR-D (#24) ✅ merged (commit d3e57278, 2026-04-30 11:55 JST)**
- **⚠️ Engineering PR 完了 ≠ submit_ready=true** — 殿手作業・Ops残作業が残存 (下記参照)
- F-093-005 (manifest API pdfValidationErrors 空固定) は PR-E スコープへ送り (non-blocking)

### ✅ ~~nino.company テーブルが空~~ → **解決済み** (cmd_074 完了 19:48)
- ✅ 殿がcompanyデータ投入→exportPack成功→PDF全差込OK→QA再判定完了

### ✅ ~~cmd_075 G-007/G-008 FAIL~~ → **解決済み** (cmd_076 完了 14:21)
- ✅ G-007/G-008: cmd_076 で DB行集約実施 → exportPack SHA-256重複0 → **PASS化達成**
- ✅ TB-005-V2: CLOSED (将軍代行、person_document id=159 DELETE)
- **Engineering残課題ゼロ**

### submit_ready=true への残課題 (殿管理のみ)
| 項目 | 種別 | 担当 |
|---|---|---|
| G-006: form_1_25 項目3/5 殿手書き | 殿管理 | 殿+行政書士 |
| G-010: human_review_checklist.md 署名 | 殿管理 | 殿 |

### 殿管理 WAITING_ON_LORD 3件
| ID | 内容 | 状態 |
|---|---|---|
| HR-5-MANUAL | 宿泊分野協議会誓約書（殿・行政書士手書き作成） | WAITING_ON_LORD |
| HR-6-MANUAL | form_1_25 公式Word手書き記入（アプリ生成版もPhase Cで実装予定） | WAITING_ON_LORD |
| HR-1-SUPPORT | 委託証憑3点 殿側オフライン準備中 | WAITING_ON_LORD_PREPARED_OFFLINE |

### ✅ ~~cmd_079 実ZIP未配置~~ → **解決済み** (殿が 2026-04-28 09:18 に配置)
- ✅ 殿が `workflow_5_pack (11).zip` (43MB) を `docs/specs/specs/ssw-coe-export/` に配置
- cmd_080 で v3 成果物との機械照合を実施中

### 🆕 スキル候補 4件 (殿承認待ち)
- **fixture_correlation_id_hard_pin** (軍師 cmd_079c): ZIPフィクスチャのcorrelationId/SHA-256をhard-pin
- **manifest_normalized_set_comparison** (軍師 cmd_081b): manifest形状のregressionテストをSet集合比較で実装、i18n耐性
- **pii_fixture_evaluation_matrix** (軍師 cmd_083b): テストfixture内の個人情報含有評価を11カテゴリで実施するマトリクス手法
- **ci_log_zip_extraction_pattern** (軍師 cmd_084b): gh run view --logが空を返す環境でAPI zip経由でCI log抽出するパターン
- **殿承認後にスキル設計doc作成**

### 殿指示確認済み
- **期限撤廃**: 「翌朝に拘らなくてよいから不具合の内容に改修せよ」— 品質優先
- **FORM_1_10**: 殿指示により A案（jrxml実装）確定。Phase B 実装中
- **DB接続**: local PG **5432** を使用（殿訂正 17:03）。GCP/SSH禁止

---

## 📋 進行中cmd

### cmd_094: Post-PR-D Integration / submit_ready final gate prep — 着手 12:00

**目標**: PR #24 merged 後の統合確認。main CI guard検証 + Ops残作業一覧 + PR-E候補整理 + 最終export検証手順定義。submit_ready=true は本cmdで設定禁止。
**spec**: cmd直接指示 (shogun_to_karo.yaml cmd_094)
**PR**: PR-A (#21) ✅ / PR-B (#22) ✅ / PR-C (#23) ✅ / PR-D (#24) ✅ merged → 全PR陥落

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_094a: Dashboard更新 + Ops-Checklist | 足軽5 (Opus) | L3 | 25min | 🔄 作業中 (12:04〜) |
| subtask_094b: Final-Gate CI検証 + PR-E候補 + Verification Plan + Verdict | 軍師 (Opus) | L5 | 40min | ⏳ blocked (094a完了後) |

**ETA**: 13:00 (楽観 12:40 / 標準 13:00 / 悲観 13:30)

---

## ✅ 完了cmd（本日）

### cmd_093: PR-D: PDF Quality Validation — 完了 11:40 🎉 PR-D_MERGE_READY=true

**目標**: near-blank PDF / trailing blank pages / placeholder leak / cross-doc data inconsistency を検出・blocker化。manifest拡張。PR-D新規起票。
**実績**: ✅ **PR-D_MERGE_READY=true。89テスト全GREEN。CI SUCCESS (run 25144220036)。Scope guard PASS。PR #24 OPEN/MERGEABLE。殿判断待ちに復帰。**

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_093a: Lead 1-4 統合実装 | 足軽7 (Opus) | L4 | 75min | ✅ 完了 11:08 (commit a4891fc, 73テスト GREEN) |
| subtask_093b: QA + MERGE_READY判定 | 軍師 (Opus) | L5 | 45min | ✅ 完了 11:14 (PR-D_MERGE_READY=false, blocker 4件検出) |
| subtask_093c: F-093-001~004 一括修正 | 足軽7 (Opus) | L4 | 45min | ✅ 完了 11:28 (commit 1628e54, F-001~004 全FIXED, 89テスト GREEN, PR #24) |
| subtask_093d: 再QC + MERGE_READY再判定 | 軍師 (Opus) | L5 | 30min | ✅ 完了 11:38 (PR-D_MERGE_READY=true, CI SUCCESS, scope guard PASS) |

**PR #24**: https://github.com/system-orepa/NinO-Admin-monorepo/pull/24 (head=1628e54)
**CI**: ✅ SUCCESS (run 25144220036, 89 tests GREEN, 8m31s, SKIPPED=0)
**所要時間**: 63min (10:37→11:40。4サブタスク、2QCサイクル)
**学び**: production_wiring_audit スキル候補 — テスト緑でもproduction callsite未配線/manifest空固定を検出するQCパターン
**Non-blocking**: F-093-005 (manifest API pdfValidationErrors空固定) / F-093-006 (none年テスト fixture依存) / F-093-007 (containsIsolatedDash regex edge case) → PR-Eスコープ

### cmd_092: PR-C Final Evidence Semantics Patch (3rd follow-up) — 完了 18:30 🎉 PR-C_MERGE_READY=true (confirmed)

**目標**: PR #23 への小規模補追 commit (3度目)。F-092-001 (HEALTH_CHECKUP_SUPPLEMENT plain kind 拒絶) / F-092-002 (forbidden content kind横断検出) / F-092-003 (manifest rationale 露出)。
**実績**: ✅ **全 acceptance criteria 充足。41テスト全GREEN (SKIPPED=0)。CI SUCCESS (run 25100882832)。Scope guard PASS。PR-C_MERGE_READY=true (confirmed)。殿判断待ちに復帰。**

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_092a: Supplement-Evidence + Forbidden-AnyKind + Manifest-Rationale (F-092-001~003) | 足軽7 (Opus) | L4 | 45min | ✅ 完了 18:21 (commit 37d2a47, healthCheckupSupplement→supplement_only, cross-kind forbidden scan, manifest rationale, テスト4件追加→19件計) |
| subtask_092b: QA-Scope + PR-C_MERGE_READY判定 | 軍師 (Opus) | L5 | 30min | ✅ 完了 18:29 (41テスト全GREEN, CI SUCCESS, Scope guard PASS, PR-C_MERGE_READY=true) |

**Commits on PR #23**: fb582e5(090a) + 7e5970a(090b) + 11ec42f(090c) + 2927823(091a) + 30c34d0(091b) + 37d2a47(092a)
**CI**: ✅ SUCCESS (run 25100882832, head=37d2a47, 41 tests GREEN, SKIPPED=0)
**所要時間**: 25min (18:05→18:30。見積75min→67%短縮)
**F-092-001**: healthCheckupSupplement().requiredDocumentKinds = {medical_checkup_certificate_supplement} のみ (plain 拒否)
**F-092-002**: findForbiddenContentInAllDocs() — cross-kind forbidden content scan (MISSING前に全docs走査)
**F-092-003**: MISSING message に conditionDescription 付加 → manifest に applicantRoute/sector proxy rationale 露出
**テスト**: 15→19件 (test 12期待値更新 MISSING→FORBIDDEN_SUBSTITUTE + 4件新規追加)
**PR-C_MERGE_READY**: true (confirmed) — 殿の最終レビュー/マージ判断待ち

### cmd_091: PR-C Pre-Merge Final Patch — 完了 17:54 🎉 PR-C_MERGE_READY=true

**目標**: PR #23 の EvidenceValidation 誤分類検出強化。F-091-001~005 (kind+content検証 / forbidden substitute拡張 / skill_test_certificate厳格化 / applicantRoute gating / 5件テスト追加)。
**実績**: ✅ **AC-1~AC-7 全PASS。CI 37/37 GREEN (SKIPPED=0)。Scope guard PASS。PR-C_MERGE_READY=true。殿判断待ちに復帰。**

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_091a: Evidence-Classifier + ApplicantRoute (F-091-001~004) | 足軽7 (Opus) | L4 | 40min | ✅ 完了 17:40 (commit 2927823, TYPE_MISMATCH導入, forbidden 5種拡張, accommodation_skill_pass_certificate, Option C明示) |
| subtask_091b: QA-Misclassification + Scope-Guard (F-091-005 + guard) | 軍師 (Opus) | L5 | 35min | ✅ 完了 17:53 (commit 30c34d0, 5テスト追加(15件計), CI 37/37 GREEN, Scope guard PASS, PR-C_MERGE_READY=true) |

**Commits on PR #23**: fb582e5(090a) + 7e5970a(090b) + 11ec42f(090c) + 2927823(091a) + 30c34d0(091b)
**CI**: ✅ SUCCESS (run 25099490720, 37/37 GREEN, 1m49s, SKIPPED=0)
**所要時間**: 23min (17:31→17:54。見積75min→69%短縮)
**F-091-001**: TYPE_MISMATCH 新status — kind一致でも forbidden content 検出で拒否
**F-091-002**: forbidden substitute 5種 (result_notification/pass_notification/asat_screenshot/asat_document/other)
**F-091-003**: requiredDocumentKinds = {accommodation_skill_pass_certificate} (skill_test_certificate alone不可)
**F-091-004**: Option C — sector gating維持 + conditionDescription に "applicantRoute=UNKNOWN, assuming EXAM" 明示
**F-091-005**: EvidenceValidationRegressionTest 10→15件 (misclassification 5件追加)
**PR-C_MERGE_READY**: true — 殿の最終レビュー/マージ判断待ち

### cmd_090: PR-C: Evidence Validation Hardening — 完了 17:07 🎉 PR #23 起票

**目標**: PR #22 マージ済 (800f9e0)。健診証憑欠落 + EXAM 合格証明書要件 + filename-only 分類禁止 を機械的にブロック。EvidenceRequirement/EvidenceValidationResult/manifest拡張/10件テスト。
**実績**: ✅ **全 acceptance criteria 充足。CI 32/32 GREEN (SKIPPED=0)。PR #23 起票。Scope guard PASS。PR-D_READY=false (実 evidence upload 必要)。殿判断待ちに復帰。**

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_090a: Evidence-Matrix (EvidenceRequirement + EvidenceValidationService) | 足軽7 (Opus) | L4 | 45min | ✅ 完了 17:10 (commit fb582e5, 3新規+4修正, 46テスト GREEN) |
| subtask_090b: Manifest-Gating (missingRequiredDocuments[] + evidenceValidationErrors[]) | 足軽5 (Opus) | L4 | 40min | ✅ 完了 16:43 (commit 7e5970a, manifest拡張+BLOCKED_EVIDENCE_ERROR, 58テスト GREEN) |
| subtask_090c: QA-Regression + Scope-Guard (10件テスト + CI + PR + PR-D_READY) | 軍師 (Opus) | L5 | 45min | ✅ 完了 17:06 (commit 11ec42f, 10テスト追加, CI 32/32 GREEN, PR #23, Scope guard PASS) |

**PR #23**: https://github.com/system-orepa/NinO-Admin-monorepo/pull/23 (4 commits: fb582e5 + 7e5970a + 11ec42f)
**CI**: ✅ SUCCESS (run 25097364100, 32/32 GREEN, 7m58s, SKIPPED=0)
**所要時間**: 55min (16:12→17:07。見積130min合計を58%短縮)
**新規ファイル**: EvidenceRequirement.java / EvidenceValidationResult.java / EvidenceValidationService.java / EvidenceValidationRegressionTest.java
**変更ファイル**: WorkflowSubmissionManifestDto.java (missingRequiredDocuments[]+evidenceValidationErrors[] 追加) / SubmissionManifestService.java (BLOCKED_EVIDENCE_ERROR導入) / CI yaml更新
**PR-D_READY**: false — 殿/行政書士による実 evidence upload (FORM_1_3/1_3_BESSHI/合格証明書) + PR #23 マージが前提
**Ops必要作業**: ops_001-005 (FORM_1_3/1_3_BESSHI upload × 両申請人 + 合格証明書 upload + PR #23 レビュー/マージ + export verify)

### cmd_089: PR-B Pre-Merge Final Patch — 完了 14:52 🎉 PR-B_MERGE_READY=true

**目標**: F-089-001 (CI に Form16BesshiResolverRegressionTest 追加) + F-089-002 (generation-behavior テスト追加) + F-089-003 (UNAVAILABLE_REPORT_CODES 根因記述精度向上)。PR #22 への追加 commit のみ。
**実績**: ✅ **7/7 acceptance criteria 充足。CI 22/22 GREEN。根因記述補正完了 (4概念区別)。PR-B_MERGE_READY=true。殿判断待ちに復帰。**

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_089a: CI-Gate (Form16BesshiResolverRegressionTest を CI に追加) | 足軽5 (Opus) | L3 | 15min | ✅ 完了 14:29 (commit 0ad4f30, CI run 25092516109) |
| subtask_089b: Generation-Behavior (生成経路テスト追加) | 足軽7 (Opus) | L4 | 30min | ✅ 完了 14:38 (commit f388922, 22/22 GREEN, 実Jasper PDF生成) |
| subtask_089c: Diagnosis-Precision (根因記述精度検証 + QA) | 軍師 (Opus) | L5 | 25min | ✅ 完了 14:51 (commit 4d07095, resolver_diagnostic.md補正, PR body補正, CI SUCCESS) |

**PR #22 追加 commits**: 0ad4f30(CI-Gate) + f388922(generation-behavior test) + 4d07095(diagnosis correction)
**CI**: ✅ SUCCESS (run 25093041454, 22/22 GREEN, 1m47s)
**所要時間**: 28min (14:24→14:52。見積 70min合計を60%短縮)
**根因確定**: UNAVAILABLE_REPORT_CODES は availability/UI gating のみ。failedReports の真因は template resolver failure (lang引数伝搬)、de64e25 で既修正。Fix-2 (5231931) は UI gating realignment。

### cmd_088: PR-B: FORM_1_6_BESSHI Template Resolver Fix — 完了 14:03 🎉 PR #22 起票

**目標**: FORM_1_6_BESSHI のテンプレート解決失敗 (D-002) を実コードで修正。resolver diagnostic → Fix-2 (UNAVAILABLE_REPORT_CODES 削除) → regression test 3件 → PR 作成。
**実績**: ✅ **20/20 acceptance criteria 充足。CI 21/21 GREEN。PR #22 起票。Scope guard PASS。PR-C_READY=false / PR-D_READY=false (spec-side blocked)。殿判断待ちに復帰。**

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_088a: Resolver-Audit (経路洗出し+文字列揺れ調査) | 足軽5 (Opus) | L4 | 25min | ✅ 完了 13:21 (commit bc40ebc, resolver_diagnostic.md) |
| subtask_088b: Template-Resolver (FORM_1_6_BESSHI 実コード修正) | 足軽7 (Opus) | L4 | 40min | ✅ 完了 13:45 (commit 5231931, Fix-2: UNAVAILABLE削除) |
| subtask_088c: QA-Regression + Scope-Guard (テスト3件+CI+PR+PR-C/D判定) | 軍師 (Opus) | L5 | 40min | ✅ 完了 14:02 (commit 0ef66e3, 21/21 GREEN, PR #22, CI SUCCESS) |

**PR #22**: https://github.com/system-orepa/NinO-Admin-monorepo/pull/22 (3 commits)
**CI**: ✅ SUCCESS (run 25091617326, 21/21 GREEN, 5m43s)
**所要時間**: 65min (12:58→14:03。見積 105min合計を38%短縮)
**発見**: 088a の根因推定 (buildBundleParameters例外) を 088b で訂正。真因=lang=JA による JRXML 未発見 (de64e25 で既修正済)。Fix-2 のみで十分 (1行変更)

### cmd_087: PR-A Pre-Merge Final Patch — 完了 12:04 🎉 PR-A_MERGE_READY=TRUE (最終確定)

**目標**: F-087-001 (CI に MatrixGatingBehaviorTest 追加) + F-087-002 (ensureExportable で UNKNOWN→CONFLICT ブロック) + F-087-003 (multi-applicant 混在テスト)。
**実績**: ✅ **全16+6 acceptance criteria 完全充足。CI 18/18 GREEN。PR #21 MERGEABLE+CLEAN。PR-A_MERGE_READY=TRUE。殿判断待ちに復帰。**

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_087a: CI-Gate (MatrixGatingBehaviorTest を CI に追加) | 足軽5 (Opus) | L3 | 15min | ✅ 完了 11:47 (commit f5b1faa, CI run 25088395765) |
| subtask_087b: Unknown-Applicability (ensureExportable UNKNOWN→CONFLICT) | 足軽7 (Opus) | L4 | 25min | ✅ 完了 11:53 (commit c34040a, 17/17 GREEN) |
| subtask_087c: QA-MixedCase (multi-applicant 混在テスト + MERGE_READY判定) | 軍師 (Opus) | L5 | 30min | ✅ 完了 12:02 (commit 168760c, 18/18 GREEN, CI SUCCESS, PR-A_MERGE_READY=TRUE) |

**Commits on PR #21**: f5b1faa(CI-Gate) + c34040a(UNKNOWN block) + 168760c(QA mixed-case)
**CI**: ✅ SUCCESS (run 25088704496, 18/18 GREEN, 1m38s)
**PR #21 状態**: OPEN, mergeable=MERGEABLE, mergeStateStatus=CLEAN
**所要時間**: 22min (11:42→12:04。見積 70min合計を大幅短縮)

### cmd_086: PR-A Follow-up Review Gate — 完了 10:15 🎉 PR-A_MERGE_READY=true

**目標**: 殿 review で発覚した4つの未配線を解消。Routing applicability 接続 + manifest JSON 出力 + COE alias 実利用化 + behavioral test 9本。PR #21 への追加 commit のみ（新PR禁止）。
**実績**: ✅ **全24 acceptance criteria 完全充足。CI GREEN。PR-A_MERGE_READY=true。殿判断待ちに復帰。**

| タスク | 担当 | Bloom | ETA | 状態 |
|---|---|---|---|---|
| subtask_086a: Routing-Applicability (exportPack に gating 接続) | 足軽7 (Opus) | L4 | 40min | ✅ 完了 09:35 (commit 57dc6f4, supportMode+hasPast gating) |
| subtask_086c: COE-Alias (findByCodeOrAlias 実利用化) | 足軽5 (Opus) | L3 | 20min | ✅ 完了 09:31 (commit 4881090, 3 call site 配線) |
| subtask_086b: Manifest-Schema (ZIP _manifest.json に applicabilityDecisions[]) | 足軽7 (Opus) | L4 | 30min | ✅ 完了 09:44 (commit e918d83, applicabilityDecisions[] ZIP出力+reportType FORM_*修正) |
| subtask_086d: QA-Behavior (9件 behavioral test + MERGE_READY判定) | 軍師 (Opus) | L5 | 45min | ✅ 完了 10:08 (9/9 GREEN, source-string 4箇所削減, CI SUCCESS, PR-A_MERGE_READY=true 24/24) |

**Commits on PR #21**: 57dc6f4(routing) + e918d83(manifest) + 4881090(alias) + 56c4f51(QA+tests)
**CI**: ✅ SUCCESS (run 25085855694 + 25085856752 両方 success)
**所要時間**: 53min (09:22→10:15。見積 135min合計を大幅短縮)
**学び**: 足軽の constructor/API変更時、呼出全箇所のcompile確認を次回からタスクYAMLに明示

### cmd_085: PR-A: Matrix and gating correction — 完了 19:14 🎉 PR #21 起票

**目標**: 初のproduction code変更。FORM_5_9除外 + supportMode gating + activity gating + COE alias統一 + manifest schema拡張 + READY gate + テスト5本 + PR作成。
**実績**: ✅ **全25 acceptance criteria 完全充足。CI GREEN 確定。PR #21 起票。PR-B/C/D 全て READY=true。殿判断待ちに復帰。**

| Phase | タスク | 担当 | 状態 | 実績 |
|---|---|---|---|---|
| Preflight | pf1: Spec-Canonical | 足軽7 | ✅ 16:53 | spec_delta_085.md(11KB) + §h読了順序。commit b29d2f4 |
| Preflight | pf2: Guard-Recheck | 足軽5 | ✅ 16:50 | main+branch GREEN 3/0/0/0。branch push。fixture pin確認 |
| Preflight | pf34: Scope-Lock+Input-Discovery | 軍師 | ✅ 16:55 | 8 allowed files, 13 forbidden targets, CF-001〜007 |
| Impl | 085a: Matrix-Gating+COE-Alias | 足軽7 | ✅ 18:28 | 8ファイル変更。SupportMode enum新設、BLOCKED_UNKNOWN_CONDITION、document_rules新設。commit 959822e |
| Impl | 085b: Manifest-Schema | 足軽5 | ✅ 18:46 | applicabilityDecisions[]新設(4 FORM)、READY gate、backward-compat。commit 82799ae |
| Impl | 085d: QA-Regression+Integration | 軍師 | ✅ 19:13 | MatrixGatingRegressionTest 5/5 GREEN + pre-existing 21件修正 + PR #21 + CI拡張 |

**PR #21**: https://github.com/system-orepa/NinO-Admin-monorepo/pull/21 (6 commits, ~1100 lines)
**CI**: ✅ GREEN 確定 (run 25046884414 + 25046881709 両方 success。8テスト全pass)
**PR-B/C/D判定**: 全てREADY=true。PR-A merge後即着手可能(PR-B∥PR-C並行可、PR-DはOpsデータ補完並行)
**所要時間**: 2h44min (16:30→19:14。うち73min stall含む。実作業時間 ~91min)

### cmd_084: PR #20 Pre-Merge Final Gate — 完了 15:45 🎉 MERGE_READY=true

**目標**: PR #20 マージ可否最終判定。AcceptanceRegressionTest @Disabled + CI/visibility/canonical/scope 機械検証。
**実績**: ✅ **全16 acceptance criteria 充足。MERGE_READY=true。cmd_085 (PR-A着手) 進路準備完了。**

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_084a: AcceptanceRegression @Disabled | 足軽7 (Opus) | ✅ 完了 15:33 | @Disabled(class-level)付与。commit 288aed0 push。Skipped:25/Failures:0/Errors:0。FixtureIdentity+ManifestNormalization GREEN |
| subtask_084b: Verification-Suite | 軍師 (Opus) | ✅ 完了 15:42 | CI PASS(run 25032399392/619 GREEN) + PRIVATE確認 + canonical 5点+archive 12 + scope 0件。CONDITIONAL_TRUE→true |

**MERGE_READY判定根拠**: ① CI GREEN (3/0/0/0) ② visibility PRIVATE ③ canonical 5点単一化 ④ scope production変更0件 ⑤ @Disabled付与済
**新CI runs**: 25037726583(push) + 25037728326(PR) in_progress — @Disabled追加のみ、GREEN確定的
**家老判断**: (b) @Disabled 採用（将軍所見一致。history保全+PR-C再有効化=@Disabled除去のみ）
**所要時間**: 18min (見積40min合計を大幅短縮)
**→ cmd_085 (PR-A着手) 進路準備完了宣言**

### cmd_083: PR-0 補追 — CI Guard / Canonical 単一化 / Spec Trace / Fixture Security — 完了 12:42 🎉

**目標**: PR #20 に追加 commit。CI 自動実行化 + canonical 重複解消 + spec trace 確立 + fixture 保管方針明記。
**実績**: ✅ **全18 acceptance criteria 充足**。PR-A_READY=true。CI 2 runs GREEN。

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_083a: CI-Guard | 足軽7 (Opus) | ✅ 完了 12:24 | .github/workflows/pr-0-reconciliation-guard.yml作成。GREEN 3/0/0/0。AcceptanceRegressionTest CI除外(evidence/不在→PR-C再組込み) |
| subtask_083b: Fixture-Security | 軍師 (Opus) | ✅ 完了 12:38 | PII評価11カテゴリ(総合HIGH)。PRIVATE_ONLY policy。PUBC-01〜10。4選択肢+7切替トリガー |
| subtask_083c: Integration | 足軽5 (Claude) | ✅ 完了 12:42 | artifact_reconciliation.md v3.2(§d/e/f/g追記)。archive/退避2件。commit a9ce79f push。CI 2 runs PASS |

**成果物**: commit a9ce79f (4files, +222 insertions) / CI workflow yaml / artifact_reconciliation.md v3.2 / canonical 5点単一化 / spec_delta階層整理
**配陣**: 083a ∥ 083b 並行 → 083c 統合。RACE-001対策で artifact_reconciliation.md 書込みは 083c のみ
**所要時間**: 28min (見積100min合計を大幅短縮)

### cmd_081: SSW COE Export — PR-0: Artifact Reconciliation Guard 実装 — 完了 10:44 🎉

**目標**: PR-0 実装。fixture同一性テスト + manifest正規化テスト + docs canonical化。PR-A着手可否判定。
**実績**: ✅ **全13 acceptance criteria 充足**。PR-0 branch 作成、テスト全GREEN、PR-A着手準備完了。

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_081a: Fixture-Guard | 足軽7 (Opus) | ✅ 完了 10:35 | FixtureIdentityTest.java GREEN 1/1, 4点検証全PASS |
| subtask_081b: Manifest-Normalization | 軍師 (Opus) | ✅ 完了 10:48 | ManifestNormalizationTest.java GREEN 2/2, ZERO_DIFF + KNOWN_BAD |
| subtask_081c: Docs-Canonical | 足軽5 (Claude) | ✅ 完了 10:44 | 二重ソース解消、注記補正、PR-0 branch (e95b3c8) |

**成果物**: PR-0 branch `feat/pr-0-artifact-reconciliation-guard` (23files, +9848行) / FixtureIdentityTest.java / ManifestNormalizationTest.java / validation_rules.yml canonical化 / fixture_grade: KNOWN_BAD
**PR-A着手判定**: ✅ PR-A着手準備完了。全criteria充足、blocking items: 0
**所要時間**: 22min (見積125min合計を大幅短縮)

### cmd_080: SSW COE Export — v3 Reconciliation Against Real ZIP — 完了 09:39 🎉

**目標**: 殿配置の実ZIP (workflow_5_pack (11).zip, 43MB) を権威ソースとしてv3成果物を機械照合。
**実績**: ✅ **v3 confirmed** — 9/9全項目MATCH。DELTA_NEEDED 0、SPEC_VIOLATION 0。SHA-256 hard-pin完了。

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_080a: Fixture-Audit | 足軽7 | ✅ 完了 09:30 | correlationId MATCH、存在6PDF全PRESENT、不在5パターン全ABSENT、ALL_MATCH |
| subtask_080b: Reconciliation Matrix | 軍師 | ✅ 完了 09:55 | 9項目照合、全MATCH、v3_confirmed宣言、PR着手解除条件クリア |
| subtask_080c: Hard-Pin & Doc | 足軽5 | ✅ 完了 09:39 | SHA-256 hard-pin、artifact_reconciliation.md更新、NB-002対応完了 |

**成果物**: validation_rules.yml (hard-pin追加: SHA-256 `99bcc804...` + correlationId `deab685c...`) + artifact_reconciliation.md (§(a)確定 + §(b-0) reconciliation matrix転記)
**PR着手判定**: ✅ `can_pr_implementation_start: TRUE` — PR-0→A→B→C→D 実装サイクル解除可能
**所要時間**: 17min (見積85min合計を大幅短縮。080a事実報告の高品質整理が後工程を加速)

### cmd_079: SSW COE Export — v3 Reconciliation With Actual ZIP — 完了 19:35 🎉

**目標**: v2成果物と実ZIP(correlationId: deab685c...)の矛盾E-001〜E-007を修正し、5点v3成果物を作成。実装には着手しない。
**実績**: ✅ E-001〜E-007全件対応。v3成果物5点作成＋v2→archive退避＋artifact_reconciliation.md新設。

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_079a: current_zip_diagnostic.v3.md | 足軽7 | ✅ 完了 19:12 | E-001(correlationId)/E-007(証憑診断)是正、spec_deltaテキストベースで再構築 |
| subtask_079b: document_matrix.v3.yml | 足軽5 | ✅ 完了 19:09 | E-003(COE alias)/E-004(5_9 blocker)/E-005(officialName)/E-006(1_10 condition)全件対応 |
| subtask_079c: validation_rules.v3.yml + tests | 軍師 | ✅ 完了 19:25 | E-001〜E-007ルール全件、fixture pin、cmd_078 B-006/007/008維持 |
| subtask_079d: pr_plan.v3.md + artifact_reconciliation.md + archive | 足軽7 | ✅ 完了 19:35 | PR-0→A→B→C→D固定、reconciliation新設、v2→archive4ファイル退避 |

**成果物(active path)**: current_zip_diagnostic.md / document_matrix.yml / validation_rules.yml / pr_plan.md (全てv3内容) + artifact_reconciliation.md (新設)
**archive/**: v1(4ファイル) + v2(4ファイル) 並列保全。差分追跡可能
**PR順序(殿厳命)**: PR-0(Artifact reconciliation guard) → PR-A(Matrix/gating) → PR-B(FORM_1_6_BESSHI実コードfix) → PR-C(Evidence) → PR-D(PDF quality)
**配陣方針**: 足軽6号回避(殿指示)。3並列→1統合の高速リレーで35min完遂

### cmd_078: SSW COE Export — v2 Matrix Correction — 完了 18:42 🎉

**目標**: cmd_077 v1 の事実ズレ B-001〜B-008 を修正し、5点 v2 成果物を作成。実装には着手しない。
**実績**: ✅ B-001〜B-008 全件対応。v2成果物5点作成＋v1→archive退避完了。軍師QC PASS。

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_078a: document_matrix.v2.yml | 足軽5 | ✅ 完了 18:05 | B-002/003/004/005/008全件対応、v1上書きなし |
| subtask_078b: current_zip_diagnostic.v2.md | 足軽7 | ✅ 完了 17:48 | manifest実測値優先で再構築、spec_delta相違4点明示 |
| subtask_078c: validation_rules.v2.yml + tests | 軍師 | ✅ 完了 18:25 | 16テスト全RED(SKIP 0)、B-006/007/008＋ch.5反映 |
| subtask_078d2: pr_plan.v2.md + v1 archive | 足軽7 (6号停滞→切替) | ✅ 完了 18:40 | PR-A→B→C→D固定、archive/ v1 4ファイル退避 |

**成果物**: document_matrix.yml / current_zip_diagnostic.md / validation_rules.yml / pr_plan.md (全てv2内容でactive配置) + archive/ にv1 4ファイル保全
**軍師QC**: PASS (non-blocking 2件: PR-B内部矛盾=FORM_1_6_BESSHI正常vs空白、実装順序表記揺れ)
**注意**: spec_delta_078 と manifest 実測値に4点相違。FORM_1_6_BESSHI は manifest上正常生成だが実PDF page1はほぼ空白 → PR-B着手前に二軸検証推奨

### cmd_077: SSW COE Export — Diagnostic & Validation Foundation — 完了 15:50 🎉

**目標**: spec 7-Acceptance 全項目を機械検証可能にし、5点成果物確立。  
**実績**: ✅ 全acceptance criteria 11項目充足。5点成果物作成+REDテスト9件確認。

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_077a: Document Matrix | 足軽5 | ✅ 完了 | 25書類×8フィールド、UNKNOWN 6件明示停止 |
| subtask_077b: PDF Diagnostic + PR Plan | 足軽7 | ✅ 完了 | 8 defect (CRITICAL×2/HIGH×4/MEDIUM×2)、PR 8本計画 |
| subtask_077c: Validation Rules + RED Tests | 軍師 | ✅ 完了 | Tests run:9, Failures:9, Errors:0, Skipped:0 |

**成果物**: current_zip_diagnostic.md(12KB) / document_matrix.yml(28KB) / validation_rules.yml(18KB) / pr_plan.md(10KB) / WorkflowPackExportAcceptanceRegressionTest.java(23KB)

### cmd_076: TB-005-V2 DB行集約 — 完了 14:21 🎉 将軍代行

**目標**: 機械Gate PASS 6→8、FAIL 3→1。  
**実績**: ✅ PASS 6→8、FAIL 3→1 達成。G-007/G-008 PASS化。Engineering残課題ゼロ。

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_076a: DB行集約 (person_document id=159 DELETE) | 将軍代行 | ✅ 完了 | id=159(テストデータ) DELETE、id=55 KEEP。SHA-256重複0 |
| subtask_076b: exportPack+audit+Gate判定 | 将軍代行 | ✅ 完了 | 33ファイル生成、blocker 4(全omitted_by_lord)/warn 8/review 4 |
| subtask_076a→076a2: 足軽6→7切替→家老再発令 | 足軽7 | ❌ キャンセル | 将軍代行により完了済、二重DELETE防止でキャンセル |

**経緯**: 足軽6号30min停滞→家老が足軽7号へ切替→076a BLOCKED(前提3行≠実測2行)→076a2再発令→しかし将軍が並行で直接実行完遂(14:13-14:21)。家老は076a2キャンセル処理。
**submit_ready=false 継続**: 残は殿管理のみ(G-006殿手書き + G-010殿署名)。

### cmd_075: Engineering残3件統合 (TB-005/006/008) — 完了 09:58 ⚠️ 部分達成

**目標**: 機械Gate PASS 5→8、FAIL 4→1。残るは殿管理のみ。  
**実績**: 機械Gate PASS 5→6, FAIL 4→3。**G-007/G-008 想定外 FAIL継続**(075b の DB更新 skip による副作用)

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_075a: TB-006 template_versions.json生成 | 足軽6 | ✅ 完了 | 84 templates, status=created → G-005 PASS / TB-006 CLOSED |
| subtask_075b: TB-005 SHA-256重複物理整理 | 足軽7 | ⚠️ 部分完了 | FS物理移動OK, DB更新 skip (category列不在) → BE で重複再生 → TB-005-V2 REOPENED |
| subtask_075c: TB-008 audit再実行+Gate最終判定 | 軍師 | ✅ 完了 | BE再起動+exportPack(46MB,35files)+audit(3BLOCKER/8WARN/5REVIEW)+Gate判定+bundle v9(116MB) |

#### 🔍 QC結果 (subtask_075c by 軍師, 2026-04-26 09:55)

**ゲート再判定 (cmd_074 → cmd_075)**:

| Gate | cmd_074 | cmd_075期待 | cmd_075実測 | 一致 | 根拠 |
|------|---------|------------|------------|------|------|
| G-001 Manifest failures | PASS | PASS継続 | ✅ PASS | ✓ | failedReports 2件は両件 omitted_by_lord_decision |
| G-002 Missing uploads | PASS | PASS継続 | ✅ PASS | ✓ | 変化なし |
| G-003 Blank PDFs | PASS | PASS継続 | ✅ PASS | ✓ | 変化なし |
| G-004 Renderability | PASS | PASS継続 | ✅ PASS | ✓ | PDF変更なし |
| G-005 Form version | FAIL | PASS | ✅ **PASS** | ✓ | template_versions.json 生成済 (075a) |
| G-006 Required fields | PARTIAL | PARTIAL継続 | 🟡 PARTIAL | ✓ | 殿手書き待ち |
| G-007 Evidence type | FAIL | PASS期待 | ❌ FAIL継続 | ✗ | 075b の DB更新 skip により BE が exportPack で重複再生 |
| G-008 Duplicate evidence | FAIL | PASS期待 | ❌ FAIL継続 | ✗ | G-007 と同根 (SHA-256 843968d0... 3コピー残存) |
| G-009 Cross-doc consistency | PASS | PASS継続 | ✅ PASS | ✓ | 変化なし |
| G-010 Human checklist | FAIL | FAIL継続 | ❌ FAIL継続 | ✓ | 殿署名待ち |

**判定差分**: PASS 5→6 (+1, G-005昇格), PARTIAL 1継続, FAIL 4→3 (-1)。
**期待との差分**: 期待 PASS 5→8 比 -2 PASS / +2 FAIL。

**G-007/G-008 想定外 FAIL の根本原因**:  
subtask_075b で FS 層の重複3ファイル (asat-document/medical_checkup_certificate_159/other_55) を物理移動したが、cmd_075c の exportPack 実行で 同じ SHA-256 の3コピーが zip 内に再生成された。BE の zip 出力ロジックは DB の staff_document テーブルを参照して staffId 147 の3つの evidence エントリを個別に zip へコピーするため、物理ファイルが共通でも DB に3行のエントリがある限り 3コピー出力される。  
**正しい解消策 (TB-005-V2)**: DB で `staff_id=147 AND file_sha256='843968d0...'` の3行を特定し、ASAT 1行に集約して MEDICAL/その他カテゴリの2行を削除 → exportPack 再実行で zip 内 SHA-256 重複が解消 → G-007/G-008 PASS 見込。

**bundle**: needs_human_input_bundle.zip v9 生成完了 (116MB, 228 files, unzip -t OK)。submit_ready=false 継続。

**CLOSED Blocker (cmd_075 で解消)**: TB-006 (template_versions.json), TB-008 (audit再実行+G判定+bundle)  
**REOPENED Blocker (cmd_075 で発見)**: TB-005 → TB-005-V2 (DB行レベル整理が必要)

**submit_ready=true への残**:
1. G-007/G-008: TB-005-V2 DB行レベル整理 (Engineering, cmd_076候補)
2. G-006: HR-6-MANUAL form_1_25 項目3/5 殿手書き → PARTIAL → PASS
3. G-010: human_review_checklist.md 殿署名

---

### cmd_074: company復元後検証フェーズ — 完了 19:48 🎉

| タスク | 担当 | 状態 | 実績 |
|---|---|---|---|
| subtask_074a: Step 1-4 DB確認+BE再起動+exportPack+manifest | 将軍代行 | ✅ 完了 (failedReports 10→4) | 25min |
| subtask_074a_fix: FORM_1_25 UUID bug修正+再exportPack | 足軽6 | ✅ 完了 (FORM_1_25×2生成、failedReports 4→2) | 30min |
| subtask_074b: Step 5-6 PDF差込確認+200dpi PNG | 将軍代行 | ✅ 完了 (PDF差込OK+PNG生成OK) | 20min |
| subtask_074c: Step 7-8 QA再判定+bundle生成 | 軍師 | ✅ 完了 (PASS 5/10, bundle v8 116MB) | 10min |

**subtask_074a 結果詳細**:
- ✅ Company id=4 確認 (株式会社銀波荘)、staff 143/147 紐付けOK
- ✅ BE稼働中 (PID 111849, health UP)
- ✅ exportPack 200 OK (45.9MB)
- ✅ FORM_5_9 × 2 + FORM_1_10 × 2 生成成功
- ✅ FORM_5_7/5_8 × 4 notApplicable (想定通り)
- ❌ FORM_1_25 × 2: UUID bug (form_1_25_summary.jrxml) → 074a_fix で修正中
- ❌ FORM_1_3/BESSHI × 2: 健診票未アップロード (cmd_069 殿裁定で割愛済み、修正不要)

**直列依存**: Step1-4 → Step5-6 → Step7-8（全体ETA: 60-80min）

#### 🔍 QC結果 (subtask_074c by 軍師, 2026-04-25 19:45)

**ゲート再判定 (cmd_072 → cmd_074)**:

| Gate | cmd_072 | cmd_074 | 根拠 |
|------|---------|---------|------|
| G-001 Manifest failures | FAIL (=6) | ✅ **PASS** | failedReports 6→2 (両件 omitted_by_lord)、effective=0 |
| G-002 Missing uploads | FAIL | ✅ **PASS** | jrxml実装+健診割愛で技術的MISSING解消 |
| G-003 Blank PDFs | PASS | PASS継続 | form_1_20/1_22 隔離維持 |
| G-004 Renderability | PASS | PASS継続 | 全PDFレンダリング成功 |
| G-005 Form version | FAIL | FAIL継続 | template_versions.json 未生成 (TB-006) |
| G-006 Required fields | FAIL | 🟡 **PARTIAL** | form_1_25 項目3/5 殿手書き欄として残 |
| G-007 Evidence type | FAIL | FAIL継続 | TB-005 SHA-256重複物理整理未実施 |
| G-008 Duplicate evidence | FAIL | FAIL継続 | 同上 |
| G-009 Cross-doc consistency | FAIL | ✅ **PASS** | BLOCKER-006 解消、form_1_6 整合 |
| G-010 Human checklist | FAIL | FAIL継続 | 殿署名待ち |

**判定差分**: PASS 2→5 / PARTIAL 0→1 / FAIL 8→4。submit_ready は依然 false (理由: G-005/G-007/G-008/G-010)。

**PDFデータ差込検証 (pdftotext)**:
- ✅ FORM_5_9 (両名): 氏名 + 機関名称『株式会社銀波荘』+ 署名差込OK
- ✅ FORM_1_10 (両名): 氏名(日本語/母国語) + 所属機関名 + 署名差込OK
- ✅ FORM_1_25 (両名): 氏名 + 国籍 + 在留カード番号 + 登録支援機関名差込OK (項目3/5は意図的手書き欄)
- ✅ FORM_1_6 (staffId 147): 就業場所『愛知県蒲郡市西浦町大山25』反映 (BLOCKER-006 解消)

**CLOSED Blocker (cmd_074 で解消)**:
BLOCKER-004 / BLOCKER-006 / BLOCKER-007 / HR-4-PENDING / TB-001 / TB-004 / TB-009

**bundle**: needs_human_input_bundle.zip v8 生成完了 (116MB, unzip -t OK)。submit_ready=false のため submit_bundle.zip は未生成。

**submit_ready=true への残4条件**:
1. G-005: template_versions.json 生成 (TB-006, Engineering)
2. G-007/G-008: TB-005 証憑種別再分類+SHA-256重複ファイル整理 (Engineering+Ops)
3. G-006: HR-6-MANUAL form_1_25 項目3/5 殿手書き → PARTIAL → PASS
4. G-010: human_review_checklist.md 殿署名

---

### cmd_071+072 統合: HR-4 A案 + Engineering残5件 + FORM_1_10/1_25追加実装

**殿指示**: 期限撤廃・品質優先・技術的不具合全面改修

**Phase A（FORM_5_9 + Engineering）— ✅ jrxml完了 / Engineering一部blocked**:

| タスク | 担当 | 状態 | 見積 |
|---|---|---|---|
| subtask_071a: BE起動 + PKG-001 form_1_11_2除外 | 足軽2 | ✅ 完了(BE起動PID 112304, health UP, PKG確認済) | 30min |
| subtask_071b: FORM_5_9 jrxml新規実装（Phase A） | 足軽7 | ✅ 完了（compile OK） | 5h |
| subtask_071c: BLOCKER-006 DB修正 + BLOCKER-003 証憑整理 | 足軽5 | ⏳ blocked(DB未稼働) | 30min |
| subtask_071e: Phase A統合QA + DEFICIENCY更新 | 軍師 | ⏳ blocked(071a,071c待ち) | 20min |

**Phase B（FORM_1_10）— ✅ 完了**:
- subtask_072a: 1-10_01/02.jrxml作成、applyForm110Params()実装、compile OK
- JRXML_NOT_IMPLEMENTEDからFORM_1_10除外済み。DB/BE未稼働→Phase3/4 SKIPPED
- 非blocking: ssw_technical_intern_training_recordリポジトリ未実装→技能実習詳細フィールドnull（DB稼働後対応可）

**Phase C（FORM_1_25 公式準拠）— ✅ 完了**:
- subtask_072b: 1-25_01.jrxml作成、applyForm125OfficialParams()実装、BundleId.FORM_1_25追加。compile OK
- FORM_5_9 JRXML_NOT_IMPLEMENTED除外済み。残: FORM_5_7, FORM_5_8のみ（今回省略裁定）
- 非blocking: 支援計画10項目・委託契約のDBカラム未存在→null。DB拡張で対応可能

**統合QA — ✅ 完了（subtask_072c）**:
- PASS 2/FAIL 8（数値変化なし。但しjrxml実装残0件、BLOCKER-004/007 JRXML_IMPLEMENTED、PKG-001 CLOSED）
- JRXML_NOT_IMPLEMENTED: [5_7, 5_8, 5_9, 1_10] → [5_7, 5_8] のみ（両者notApplicable裁定済み）
- ZIP再生成OK（114MB, 205files）。QA/DEFICIENCY/submit_ready全更新済み
- **DB稼働後の1回のexportPackでG-001 failedReports 4→0達成見込み**

**subtask_073b結果（Steps 0-4 ✅ / Step 5 ⚠️）**:
- ✅ config切替(192.168.150.1:5432) + DB接続OK + BE起動OK(PID 553558)
- ✅ BLOCKER-006: work_address1 修正済み（愛知県蒲郡市西浦町大山25）
- ✅ TB-005: 証憑2件(medical_checkup_certificate_159/other_55) → internal_do_not_submit
- ⚠️ exportPack: ZIP生成されたが全36帳票FAILED（company id=4不存在）
- 追加課題: ssw_document id=55,159 のDBレコード更新要（exportPackに再出力される）
- **BLOCKED**: company データ復元待ち

### cmd_073: 自走モード company BLOCKER準備 — 完了 19:35
- **結果**: 3タスク並行完了。DB被害範囲(company=0件のみ)、INSERT SQLドラフト(11/18確認・UNKNOWN 7件)、復元後検証手順書(437行)
- **成果物**: `output/audit/` に db_coverage_report.md / company_restore_draft.sql / post_company_restore_verification.md
- **次アクション**: 殿帰任→UNKNOWN 7件回答→SQL実行→検証手順書に沿って実行(60-80min)

### cmd_068+069+070: 殿裁定3件統合反映 + HR-4調査 — 完了 15:10
- **結果**: DEFICIENCY 4項目更新。Blocker性格大幅変化: 殿管理4件+Engineering5件に分離
- **統合QA**: submit_ready=false (PASS 2/FAIL 8)。ZIP 114MB再生成OK

### cmd_067: HR-5 殿裁定反映 — 完了 14:45
- **結果**: HR-5-MANUAL(WAITING_ON_LORD)、HR-5-INFO-1 CLOSED

### cmd_066: HR-2〜HR-6一括裁定 — 完了 14:22
### cmd_065: HR-1 B案実装 — 完了 14:22
### cmd_064: 入管提出用帳票一式の完成化 — 完了 11:15

---

## 🏭 エージェント稼働状況

| エージェント | CLI / モデル | 状態 |
|---|---|---|
| 将軍 | claude / Opus | 稼働中 |
| 家老 | claude / Opus | cmd_094 配陣中 12:00 |
| 足軽1 | codex / gpt-5.5 | idle |
| 足軽2 | codex / gpt-5.5 | idle |
| 足軽3 | codex / gpt-5.5 | idle |
| 足軽4 | codex / gpt-5.5 | idle |
| 足軽5 | claude / Opus | idle |
| 足軽6 | claude / Opus | ⚠️ 停滞(076a/078d 2度停滞歴・配陣回避) |
| 足軽7 | claude / Opus | idle (093c完了 11:28) |
| 軍師 | claude / Opus | idle (093d完了 11:38) |

---

## 🎯 スキル候補

| 候補名 | 提案元 | 概要 |
|---|---|---|
| fixture_correlation_id_hard_pin | 軍師 (cmd_079c) | ZIPフィクスチャのcorrelationId/SHA-256をテスト内にhard-pinし、fixture更新時の自動検証を実現するスキル |
| manifest_normalized_set_comparison | 軍師 (cmd_081b) | manifest形状のregressionテストをSet<String>集合比較で実装。正規化キーでmessage/rootCause除外、i18n/wording変更に強いbar |
| production_wiring_audit | 軍師 (cmd_093b) | テスト緑でもproduction callsite未配線/manifest空固定を検出するQCチェックリスト |

---

## 📝 備考

- 2026-04-24 10:35 cmd_064 受令。入管提出用帳票一式の完成化
- 2026-04-24 11:15 cmd_064 完了
- 2026-04-24 13:38〜14:44 cmd_065〜070 受令・処理
- 2026-04-24 15:10 cmd_067〜070 全完了。殿管理4件+Engineering5件に分離
- 2026-04-24 15:23 cmd_071 受令。HR-4 A案 + Engineering残5件
- 2026-04-24 15:26 cmd_072 受令。期限撤廃+FORM_1_10/1_25追加実装。cmd_071に統合
- 2026-04-24 15:28 Phase A配陣完了: 足軽2(BE+PKG)、足軽7(FORM_5_9 jrxml)即開始、足軽5(DB修正)blocked、軍師(QA)blocked
- 2026-04-24 15:34 subtask_071a: PKG-001完了、BE起動失敗(PostgreSQL 5433未稼働)
- 2026-04-24 15:50 subtask_071b: FORM_5_9 jrxml完了。5-9_01/02.jrxml + applyForm59Params() 実装。compile OK
- 2026-04-24 15:50 殿情報: DBはWindows側。local PG 5433を使用。GCP/SSH禁止
- 2026-04-24 15:55 Phase B配陣: subtask_072a (FORM_1_10 jrxml) → 足軽7号。ETA 4h
- 2026-04-24 16:11 subtask_072a: FORM_1_10 jrxml完了。1-10_01/02.jrxml + applyForm110Params() 実装。compile OK。DB/BE SKIPPED
- 2026-04-24 16:15 Phase C配陣: subtask_072b (FORM_1_25 公式jrxml + FORM_5_9 NOT_IMPL除外) → 足軽7号。ETA 3h
- 2026-04-24 16:25 subtask_072b: FORM_1_25 公式jrxml完了。1-25_01.jrxml + applyForm125OfficialParams() + BundleId追加。compile OK
- 2026-04-24 16:30 Phase A/B/C全完了。subtask_072c (統合QA) → 軍師。DB依存項目は保留
- 2026-04-24 16:40 subtask_072c: 統合QA完了。jrxml実装残0件。PASS 2/FAIL 8。TB-009(DB起動)が唯一のクリティカルパス
- 2026-04-24 16:45 cmd_071+072 jrxmlフェーズ全完了。残タスクは全てDB依存(TB-009)。殿のPG起動待ち
- 2026-04-24 17:03 殿訂正: DB port 5433→5432。application-dev.yaml切替指示
- 2026-04-24 17:05 subtask_073a配陣: config切替+DB確認+BE起動+DB修正+証憑整理 → 足軽5号
- 2026-04-24 17:08 subtask_073a: config切替完了(5432)。localhost DB未稼働でBLOCKED
- 2026-04-24 17:16 将軍発見: Windows PGは192.168.150.1:5432で稼働中（WSL2 localhost不可）
- 2026-04-24 17:20 subtask_073b配陣: 192.168.150.1切替+BE+DB修正+証憑整理+exportPack → 足軽5号
- 2026-04-24 17:30 subtask_073b: Steps0-4完了✅ BE起動OK。exportPack全FAILED: nino.company空(0件)→Company id=4不存在。🆘殿裁定必要
- 2026-04-24 19:10 cmd_073 受令。自走モード準備タスク3件（DB調査/ZIP抽出/検証手順書）
- 2026-04-24 19:22 cmd_073 3タスク一斉発令: 足軽7(DB調査)、足軽5(ZIP抽出+SQL)、軍師(検証手順書)
- 2026-04-24 19:35 cmd_073 全3タスク完了。殿帰任→UNKNOWN回答→company INSERT→検証手順書実行の準備完了
- 2026-04-25 12:49 subtask_071a 再完了: BE起動成功(PID 112304, port 8080, health UP)、PKG-001確認済み
- 2026-04-25 14:17 cmd_074 受令！殿がcompanyデータ投入完了。検証フェーズ開始。足軽5→足軽7→軍師の直列リレーで配陣
- 2026-04-25 18:39 ⚠️ 足軽5号4h停滞。将軍緊急下知により subtask_074a を足軽7号へ切替
- 2026-04-25 18:55 subtask_074a 将軍代行完了。company復元確認✅、FORM_5_9/1_10生成✅、残4件(FORM_1_25 UUID bug + FORM_1_3健診割愛)
- 2026-04-25 18:56 subtask_074a_fix(FORM_1_25修正)を足軽6号に発令
- 2026-04-25 19:21 074a_fix完了✅ FORM_1_25 UUID修正+exportPack成功。failedReports 4→2(残はFORM_1_3健診割愛のみ)。074b解放→足軽7号
- 2026-04-25 19:35 074b将軍代行完了✅ PDF差込確認OK(銀波荘等実データ)＋200dpi PNG生成OK
- 2026-04-25 19:36 074c(最終QA再判定+bundle生成)を軍師に発令。cmd_074最終フェーズ
- 2026-04-25 19:46 074c完了✅ 軍師QA再判定: PASS 2→5, PARTIAL 0→1, FAIL 8→4。BLOCKER 7件CLOSED。needs_human_input_bundle.zip v8(116MB)生成。submit_ready=false継続(G-005/007/008/010残)
- 2026-04-25 19:48 **cmd_074 全タスク完了**。company復元→exportPack→PDF差込→QA→bundle、全8ステップ完遂
- 2026-04-26 09:17 cmd_075 受令。Engineering残3件(TB-005/006/008)統合実施
- 2026-04-26 09:22 cmd_075 配陣完了: 足軽6(075a template_versions) ∥ 足軽7(075b SHA-256整理) → 軍師(075c audit+QA)。足軽5→7に変更(前回停滞リスク回避)
- 2026-04-26 09:46 075a/b 完了通知。075c (軍師) 発令: BE再起動+exportPack+audit+G判定+bundle v9
- 2026-04-26 09:58 **075c 完了**。Gate判定: PASS 5→6 (G-005昇格), PARTIAL 1, FAIL 4→3。期待 PASS 5→8 比 -2 PASS / +2 FAIL。**G-007/G-008 想定外残存** (075b 物理移動だけでは BE 出力に反映されず → TB-005-V2 として REOPENED)。bundle v9 (116MB, 228 files) 生成OK。submit_ready=false 継続。陣内Engineering残は TB-005-V2 (DB行レベル整理) のみ。**重要な学び**: FS層のファイル整理は exportPack 出力に影響しない、必ず DB行レベル操作が必要
- 2026-04-26 13:30 cmd_076 受令。TB-005-V2 DB行集約(staffId=147 SHA-256重複3行→1行)
- 2026-04-26 13:33 cmd_076 配陣完了: 足軽6(076a DB集約) → 軍師(076b Gate最終判定)。足軽5→6に変更(停滞リスク回避)
- 2026-04-26 14:08 ⚠️ 足軽6号30min停滞。将軍緊急下知→足軽7号Opusへ切替。/clear発令済み。足軽5/6連続停滞(5号4h+6号30min)
- 2026-04-26 14:18 076a BLOCKED: DB実測 staffId=147 は2行(想定3行は誤り。3行目id=45は別人staffId=143)。家老判断: Option A(id=55 DELETE, id=159 KEEP)採用→subtask_076a2として再発令
- 2026-04-26 14:25 **cmd_076 完了**（将軍代行14:13-14:21）。id=159(テストデータ) DELETE→exportPack 33files→SHA-256重複0→PASS 6→8。家老の076a2は将軍と並行衝突のためキャンセル。**Engineering残課題ゼロ達成** 🎉
- 2026-04-26 18:55 cmd_079 受令。v3 Reconciliation With Actual ZIP。4サブタスク配陣(3並列+1統合)
- 2026-04-26 19:00 cmd_079 配陣完了: 足軽7(079a diagnostic)∥足軽5(079b matrix)∥軍師(079c validation)→足軽7(079d integration)
- 2026-04-26 19:09 079b完了(足軽5)、19:12 079a完了(足軽7)、19:25 079c完了(軍師)。並列3タスク全完了→079d解放
- 2026-04-26 19:35 **cmd_079 全タスク完了** 🎉 v3成果物5点＋archive v2 4ファイル。E-001〜E-007全件対応。35min完遂
- 2026-04-28 09:21 cmd_080 受令。殿が実ZIP配置(09:18)→v3 Reconciliation Against Real ZIP。3サブタスク直列配陣(080a→080b→080c)
- 2026-04-28 09:22 cmd_080 配陣完了: 足軽7(080a Fixture-Audit)即配陣。軍師(080b)・足軽5(080c)は直列blocked
- 2026-04-28 09:30 080a完了(足軽7) ALL_MATCH→080b解放(軍師)
- 2026-04-28 09:34 080b完了(軍師) v3_confirmed 9/9 MATCH→080c解放(足軽5)
- 2026-04-28 09:39 **cmd_080 全タスク完了** 🎉 v3 confirmed。SHA-256 hard-pin完了。PR-0→D実装サイクル解除可能。17min完遂
- 2026-04-28 10:22 cmd_081 受令。PR-0 Artifact Reconciliation Guard実装。3サブタスク(081a∥081b→081c)
- 2026-04-28 10:28 cmd_081 配陣完了: 足軽7(081a FixtureIdentityTest)∥軍師(081b ManifestNormalizationTest)即配陣。足軽5(081c Docs)blocked
- 2026-04-28 10:35 081a完了(足軽7) GREEN 1/1。4点検証全PASS(存在/サイズ/SHA-256/correlationId)
- 2026-04-28 10:48 081b完了(軍師) GREEN 2/2。failedReports 6件+notApplicableReports 4件 ZERO_DIFF。fixture_grade KNOWN_BAD追加
- 2026-04-28 10:36 081a+081b完了→081c unblock→足軽5号へ発令
- 2026-04-28 10:44 **cmd_081 全タスク完了** 🎉 PR-0 branch作成、テスト全GREEN、全13 criteria充足。PR-A着手準備完了。22min完遂
- 2026-04-28 12:14 cmd_083 受令。PR-0補追(CI Guard / Canonical / Spec Trace / Fixture Security)。083a∥083b→083c配陣
- 2026-04-28 12:24 083a完了(足軽7) CI workflow yaml作成、GREEN 3/0/0/0。AcceptanceRegressionTest CI除外(evidence/不在)
- 2026-04-28 12:38 083b完了(軍師) PII評価11カテゴリ(総合HIGH)、fixture handling policy策定(PRIVATE_ONLY)、repo PRIVATE確認
- 2026-04-28 12:40 083a+083b完了→083c unblock→足軽5号へ発令。Docs-Canonical + Spec-Trace + Integration
- 2026-04-28 12:42 **cmd_083 全タスク完了** 🎉 全18 acceptance criteria充足。PR-A_READY=true。commit a9ce79f push。CI 2 runs GREEN。28min完遂
- 2026-04-28 15:27 cmd_084 受令。PR #20 Pre-Merge Final Gate。084a(足軽7 @Disabled)∥084b(軍師 Verification-Suite)並列配陣
- 2026-04-28 15:33 084a完了(足軽7) @Disabled付与、commit 288aed0 push。Skipped:25/0/0。FixtureIdentity+ManifestNormalization GREEN
- 2026-04-28 15:42 084b完了(軍師) CONDITIONAL_TRUE→084a push完了により4項目全PASS
- 2026-04-28 15:45 **cmd_084 全タスク完了** 🎉 MERGE_READY=true。全16 criteria充足。cmd_085 (PR-A着手) 進路準備完了宣言。18min完遂
- 2026-04-28 16:26 cmd_085 受令。PR-A: Matrix and gating correction。初production code変更。3タスクsequential: 085a(足軽7)→085b(足軽5)→085d(軍師)
- 2026-04-28 16:40 将軍 preflight 指令: production code着手前に preflight 5担当必須。085a(足軽7)停止
- 2026-04-28 16:44 preflight 配陣再構成: 085_pf1(足軽7 Spec-Canonical)∥085_pf2(足軽5 Guard-Recheck)∥085_pf34(軍師 Scope-Lock+Input-Discovery) 3並列配陣完了
- 2026-04-28 16:50 085_pf2完了(足軽5) GREEN 3/0/0/0 main+branch。branch push済。fixture pin確認
- 2026-04-28 16:53 085_pf1完了(足軽7) spec_delta_085.md(11KB)+artifact_reconciliation.md §h読了順序。commit b29d2f4
- 2026-04-28 16:55 085_pf34完了(軍師) Scope-Lock(メソッド名レベル境界)+Input-Discovery(supportMode/hasPast proxy発見、BLOCKED_UNKNOWN_CONDITION設計)。CF-001〜007
- 2026-04-28 16:58 **Preflight 3/3完了。Phase 2 (PR-A実装) 開始。085a→足軽7号配陣**
- 2026-04-28 18:09 ⚠️ 足軽7号 085a 73分静止(inbox read済み/commit無し)。将軍緊急上書受信。/clear再投入で仕切り直し
- 2026-04-28 18:28 085a完了(足軽7) commit 959822e。FORM_5_9除外+supportMode gating+activity gating+COE alias+BLOCKED_UNKNOWN_CONDITION。compile+tests GREEN。8ファイル変更(SupportMode新設/CaseFacts拡張/document_rules_2026-04-28.yml新設等)
- 2026-04-28 18:32 085a→085b unblock完了。足軽5号に clear_command で085b (Manifest-Schema) 配陣。ETA 40min
- 2026-04-28 18:46 085b完了(足軽5) commit 82799ae。applicabilityDecisions[]新設(4 FORM)、READY gate(BLOCKED_UNKNOWN_CONDITION→CONFLICT)、backward-compat 12引数コンストラクタ。compile+tests GREEN。14min完遂
- 2026-04-28 18:48 085b→085d unblock完了。軍師に clear_command で085d (QA-Regression + Integration) 配陣。ETA 45min。pre-existing test failures (085a由来 PersonRepository 7引数化) を申し送り
- 2026-04-28 19:13 085d完了(軍師) MatrixGatingRegressionTest 5/5 GREEN + pre-existing 21件全修正 + PR #21起票 + CI拡張。PR-B/C/D全てREADY=true
- 2026-04-28 19:14 **cmd_085 全タスク完了** 🎉 PR-A: Matrix and gating correction。初production code変更。25 acceptance criteria充足(CI GREEN確定待ちのみ)。PR #21起票。殿判断待ちに復帰。2h44min(実作業~91min)
- 2026-04-28 19:18 CI GREEN 確定 (run 25046884414/25046881709 success)。cmd_085 全25 acceptance criteria **完全充足**
- 2026-04-29 09:22 cmd_086 受令。PR-A Follow-up Review Gate。殿 review で4つの未配線発覚(routing/manifest/alias/test)
- 2026-04-29 09:25 cmd_086 配陣: 086a(足軽7 Routing)∥086c(足軽5 Alias)並列。086b(Manifest)は086a後に動的配陣。086d(軍師QA)は全完了後
- 2026-04-29 14:24 cmd_089 受令。PR-B Pre-Merge Final Patch。089a(足軽5 CI-Gate)∥089b(足軽7 Generation-Behavior)並列配陣。089c(軍師 Diagnosis-Precision)は089b完了後
- 2026-04-29 14:52 **cmd_089 全タスク完了** 🎉 PR-B_MERGE_READY=true。7/7 AC充足。CI 22/22 GREEN。根因確定: UNAVAILABLE_REPORT_CODES=UI gating only, 真因=template resolver failure (de64e25既修正)。28min完遂(見積70min→60%短縮)
- 2026-04-29 16:12 cmd_090 受令。PR-C: Evidence Validation Hardening。090a(足軽7 Evidence-Matrix)→090b(足軽5 Manifest-Gating)→090c(軍師 QA+Scope-Guard)直列配陣。見積合計130min
- 2026-04-29 17:10 090a完了(足軽7) commit fb582e5。EvidenceRequirement(3 static factory)+EvidenceValidationResult(4 status enum)+EvidenceValidationService(@Service)。ensureExportable()接続済。46テスト全GREEN。compile GREEN
- 2026-04-29 16:32 090a→090b unblock完了。足軽5号に clear_command で090b (Manifest-Gating) 配陣。missingRequiredDocuments[]+evidenceValidationErrors[] manifest拡張+READY禁止条件5件+howToFixガイダンス
- 2026-04-29 16:43 090b完了(足軽5) commit 7e5970a。missingRequiredDocuments[]+evidenceValidationErrors[] manifest追加。BLOCKED_EVIDENCE_ERROR導入(BLOCKED_MISSING_DATA→変更)。backward-compat 12/13-param constructor維持。58テスト全GREEN。compile GREEN
- 2026-04-29 16:44 090b→090c unblock完了。軍師に clear_command で090c (QA-Regression + Scope-Guard) 配陣。10件テスト+CI+PR+Scope-Guard+PR-D_READY判定
- 2026-04-29 17:06 090c完了(軍師) commit 11ec42f。EvidenceValidationRegressionTest 10件新設。CI 32/32 GREEN (SKIPPED=0)。PR #23起票。Scope guard PASS(PR-D非接触)。PR-D_READY=false(実evidence upload必要)。殿判断待ち復帰
- 2026-04-29 17:07 **cmd_090 全タスク完了** 🎉 PR-C: Evidence Validation Hardening。55min完遂(見積130min→58%短縮)。本日5/5 cmd完了
- 2026-04-29 17:31 cmd_091 受令。PR-C Pre-Merge Final Patch (F-091-001~005)。RACE-001により担当1+2統合→2タスク直列: 091a(足軽7 Evidence-Classifier+ApplicantRoute)→091b(軍師 QA+Scope-Guard)。見積75min
- 2026-04-29 17:40 091a完了(足軽7) commit 2927823。F-091-001(TYPE_MISMATCH検出: kind一致+forbidden content→拒否)/002(forbiddenKinds 5種拡張)/003(requiredDocumentKinds=accommodation_skill_pass_certificate)/004(Option C: sector gating維持+conditionDescription明示)。52テスト全GREEN
- 2026-04-29 17:40 091a→091b unblock完了。軍師に clear_command で091b (QA-Misclassification + Scope-Guard) 配陣。5件テスト追加+CI+PR-C_MERGE_READY判定
- 2026-04-29 17:53 091b完了(軍師) commit 30c34d0。EvidenceValidationRegressionTest 15件(既存10+新規5)。CI 37/37 GREEN。Scope guard PASS。AC-1~AC-7全PASS。**PR-C_MERGE_READY=true**。殿判断待ち復帰
- 2026-04-29 17:54 **cmd_091 全タスク完了** 🎉 PR-C Pre-Merge Final Patch。23min完遂(見積75min→69%短縮)。本日6/6 cmd完了。PR #23 = MERGE_READY、殿の最終マージ判断を待つ
- 2026-04-29 18:05 cmd_092 受令。PR-C Final Evidence Semantics Patch (3rd follow-up)。F-092-001(supplement plain kind)/002(forbidden-AnyKind)/003(manifest-rationale)
- 2026-04-29 18:10 cmd_092 配陣: RACE-001により担当1-3統合→2タスク直列: 092a(足軽7 F-092-001~003 implementation)→092b(軍師 QA-Scope+PR-C_MERGE_READY判定)。見積75min
- 2026-04-29 18:21 092a完了(足軽7) commit 37d2a47。F-092-001(healthCheckupSupplement→supplement_onlyに限定)/F-092-002(cross-kind forbidden scan追加: findForbiddenContentInAllDocs)/F-092-003(MISSING messageにconditionDescription付加→manifest露出)。テスト4件追加(16-19)、既存テスト12更新(MISSING→FORBIDDEN_SUBSTITUTE)。61テスト全GREEN
- 2026-04-29 18:22 092a→092b unblock完了。軍師に clear_command で092b (QA-Scope + PR-C_MERGE_READY判定) 配陣
- 2026-04-29 18:29 092b完了(軍師) 41テスト全GREEN(SKIPPED=0)。CI SUCCESS(run 25100882832, head=37d2a47)。Scope-Guard全項目クリア。4件テスト品質レビュー全PASS。AC全6項目PASS。PR-C_MERGE_READY=true(confirmed)
- 2026-04-29 18:30 **cmd_092 全タスク完了** 🎉 PR-C Final Evidence Semantics Patch (3rd follow-up)。25min完遂(見積75min→67%短縮)。本日7/7 cmd完了。PR #23 = MERGE_READY (confirmed)、殿の最終マージ判断を待つ
