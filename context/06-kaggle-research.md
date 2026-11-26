# Kaggle and research
Account link from source receipts: [shubhidixit06](https://www.kaggle.com/shubhidixit06). Cross-account work exists; distinguish personal verified result from copied/upstream score, and preserve credits. This is historical summary; inspect latest ledgers.

## Name That LLM (NTL)
[Competition](https://www.kaggle.com/competitions/name-that-llm) · [private archive](https://github.com/ShubhiDixit09/kgl.llm) · [latest handoff](https://github.com/ShubhiDixit09/kgl.llm/blob/main/docs/RESUME_LATEST.md) · [research](https://github.com/ShubhiDixit09/NTL-myRS).
| Date | Personal / experimental status |
|---|---|
| Oct28 | 0.658 |
| Nov5–12 | 0.667 (E070 V3, E122 V2); Nov12 dossier 233 ledger rows / 110 families E000–125; E124 pending, E125 packaging failure |
| Nov14 | E126 V2 0.673, earlier separate-account result recorded |
| Nov20–22 | E145 V1/script371379199 0.703 control; E146/E148 0.703; E149 GLM L256 replay +0.000534 BA, dual T4 59m25s, below +0.004 gate; E150 9 fixes/27 damages; E151 V1/371910868 0.706 copied Areeb V16; E154 V2/372086672 0.702; E155 reproduce 0.709 then isolate router plan |
| Nov23–24 | Source latest handoff verifies scored **0.720** Sibling Odds V1/script372936424 parent. Public sources reported 0.716 José V3 (GLM prefix, likelihood 1.5), 0.721 Areeb Preserve GLM-to-Fable Corrections and zayd88903; upstream not personal scores. |
| Nov24 | CPU Kimi/Flash reused-panel gate +0.004453 BA18, 15 fixes/0 damage, then typography protection freeze selected no switch. GPU reader V3 wrong hidden size failed; V4/373616930 completed 5 folds, 45 updates per arm, 450 rows/150 prompt families ordinary BA3 .36222 vs matched .36889, delta .00667, diagnostic CI [-.01111,.02667], inconclusive. No promotion. |
| Nov25 | GPT parent calibration V2/373627047: 2601 reused capture rows, 565 eligible GPT-trio decisions; nested group +0.003177 BA18, 48 changes,22 fixes/11 damage, paired interval [.000572,.006082]; frozen fullfit +.002909. Exploratory reused-panel evidence. Exact inference candidate [373628702](https://www.kaggle.com/code/shubhidixit06/ntl-gpt-parent-calibration?scriptVersionId=373628702) queued, no terminal result or submission verified by source latest note. Browser access interrupted and paid fallback not authorized. Preserve exact candidate; no duplicate. |
| Nov26 | Latest actual score not rechecked on Kaggle in this archive task. |

Source links: [ledger](https://github.com/ShubhiDixit09/kgl.llm/blob/main/experiments/ledger.csv), [submission ledger](https://github.com/ShubhiDixit09/kgl.llm/blob/main/submissions/ledger.csv), [Nov11 handoff](https://github.com/ShubhiDixit09/kgl.llm/blob/main/docs/NTL_MASTER_HANDOFF_THROUGH_E121_2026-11-11.md). Older 0.673 README stale compared with latest source note.

## Research: single-response LLM attribution
[NTL-myRS](https://github.com/ShubhiDixit09/NTL-myRS) migrated Nov15; paired copy in kgl.llm/research_final; [migration policy](https://github.com/ShubhiDixit09/NTL-myRS/blob/main/migration/DUAL_REPOSITORY_POLICY.md); [empirical report](https://github.com/ShubhiDixit09/NTL-myRS/blob/main/artifacts/EMPIRICAL_REPORT.md). Working title Training Seed-Group Adjustment for Single-Response LLM Attribution: A Fixed-Benchmark Study.
- Nov12–13 cross-account recovery dossier/handoff; 07_EXECUTION_SPEC, 08_RECOVERY_AND_CRITICAL_REVIEW; literature and novelty audit, HOLD on original prompt/source provenance; 45 synthetic tests + helper registry 5 tests reported earlier.
- Final fixed v2 MAABench joint condition, frozen E5-small-v2, multinomial L2, A raw, B training seed-group removal, R random, G generic PCA, C privileged same-seed/role centering. 10k train/2k validation/2k ID/4500 joint rows.
| Arm | Validation BA | ID BA | Joint BA |
|---|---:|---:|---:|
| A | 76.60% | 76.10% | 37.00% |
| B | 77.25% | 75.30% | 36.89% |
| R | 76.00% | 75.85% | 36.33% |
| G | 69.35% | 69.85% | 32.78% |
| C | 87.45% | 87.70% | 48.89% |
- B–A −0.11pp, interval [−0.58,+0.40]pp diagnostic only; B corrected64, damaged69 joint. C has privileged inputs. SAL prior-art overlap; no proven algorithmic novelty, no convincing standalone paper contribution. Fixed study completed, no further tuning on consumed tests, no manuscript submission justified yet. Earlier HOLD remains for original provenance. Report not a publication.

## CASMI26 (Enveda)
[Competition](https://www.kaggle.com/competitions/enveda-CASMI26-molecule-id-mass-spectra) · [repo](https://github.com/ShubhiDixit09/casmi) · [ledger](https://github.com/ShubhiDixit09/casmi/blob/main/docs/EXPERIMENTS.md). LC-MS/MS -> up to25 SMILES, MRR@25, RDKit 2026.03.3 tautomer-canonicalized 2D connectivity.
- E001 Heliosli 0.496 upstream, private inputs/non-versioned attachments blocked own submission.
- E002 Flexonafft anchored spectral network V20, own script372067903 verified **0.495** Nov21.
- E003 coverage: 275,810 labeled connectivities, 176,605 compatible precursor evidence at ≥2 energy views; 512-structure cosine pilot zero proposals, 128-structure funnel zero two-view proposals. Entropy agreement rank2 experimental submission script372155937, gate not met, outcome unknown here.
- E004 neutral mass promotion audit Nov21–22: 12 molecules, zero qualifying hits; no change and no submission, 0.495 retained.
- E006/E007 queue constraints Nov23–26; GPU slots occupied by my9999, casmi26-0.486-public and NTL jobs, user asked retain both NTL jobs; completion reported Nov24 but exact E007 submission and score not verified here. Nov26 QCC Chemistry Weight Refit & DQI Rewrites notebook run recorded.
- Public landscape Nov22–24: 0.508 heliosli Public Inference Pipeline v4 Final; 0.506 pablodiegoo, mizeroluckygall, jnliang, easonyanyan; 0.509 in xinghe0124 VT509 notebook title (not verified score). Fork reproducibility not guaranteed; pinned inputs and scoring execution matter. Latest score not independently checked here.
- Nov21 repo public notebook preference superseded by later user instruction to keep new CASMI notebooks private (Nov23 chat); verify before publishing.

## Gemma 4 Developer Agent
[repo](https://github.com/ShubhiDixit09/kgl.gma) · [competition](https://www.kaggle.com/competitions/gemma-4-developer-agent). Build with Gemma prize pool $75k recorded; agent.yaml, 12B/31B and four L4 context, calibration 4/6→10/24; private 12-task 512-token 4/12 vs 2048-token 3/12. Oct26 31B baseline public score 0.15, commit75ee314; later copied Budget-Aware Coding Agent v2 yielded 0.17 personally vs upstream 0.22. Other 0.22 upstream names Version 1 Added Adaptor, Gemma 4 Repair Lab, 3 Tweaks 40 Tool Calls. Entry confirmation Nov26; deadline Dec3 per recovered alert. Final result unknown.

## Learning and badges
[mykgl](https://github.com/ShubhiDixit09/mykgl): Oct24 independent exercises, dataset-quality toolkit, reconstructed notebooks/outputs, activity logs/tests. V4 old 3-row output; expanded 12-row toolkit locally tested, not deployed at snapshot. Oct24–Nov19 badge count 12→13, dataset usability 1.76/10→5.88/10, goal >90%, reusability ≥9, API Notebook Creator badge pending (web editor used). Nov21 Stylish and Agent of Discord, Nov24 Submission Streak, Nov25 Research Competitor. Actual latest total not recovered. Nov25 teams BAWANDAR and Shubhi Dixit merged; competition not established. Prior leaderboard searches Krishna Anchal, Faaiz Hussain and Govind Upadhyay in CASMI/NTL.
