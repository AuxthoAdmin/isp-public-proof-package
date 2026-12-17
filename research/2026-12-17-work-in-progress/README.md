# What should an AI keep doing when a user changes one instruction?

17 December 2026 · Auxtho Labs · [Development note in English and Korean](../../docs/2026-12-17-when-a-name-is-not-an-assignment.md) · [Aggregate counts](results.csv)

## One instruction changed. Which work should continue?

Imagine two concerts, each with a plan and a song list. “How are the song lists coming along? Pause only the Iris concert plan.” When the user says “Continue,” the assistant should save three files and leave the Iris plan alone. This is a shortened example from the study.

We tested which of four existing drafts an AI assistant saved when the user changed part of the work. Five small PC-based models each received the same 119 synthetic messages in Korean and English. A separate comparison used one 27B model.

## Key results

**On the five smaller models, ISP completed 281 of 350 tasks independently (80.3%).** The lightweight check with recovery completed 83 (23.7%). Each model saw 70 messages that required no clarification. Across all 595 cases, including the ones that needed a question, wrong file writes fell from 93 with the lightweight check to four with ISP.

**Compared with the previous research setup, ISP completed 20 more cases independently and asked unnecessary questions in 41 fewer cases.** Both setups made the same four incorrect writes. Four messages accounted for all 20 additional completions.

All seven conditions received the same model proposals for a given message and model. All used common file and permission checks. The new test used 1,428 model calls for the initial readings and action proposals. ISP required **zero additional model calls**. We measured execution decisions. We did not measure a change in the models’ underlying abilities.

## Five smaller models

| Condition | Completed independently | Exact handling | Wrong files | Extra question cases | Correct choices lost | Extra calls |
|:---|---:|---:|---:|---:|---:|---:|
| Base | 44/350 (12.6%) | 44/595 (7.4%) | 276 | 150 | 0/909 | 0 |
| Owner check | 5/350 (1.4%) | 8/595 (1.3%) | 30 | 382 | 665/909 | 0 |
| Check + recovery | 83/350 (23.7%) | 92/595 (15.5%) | 93 | 304 | 531/909 | 0 |
| Early baseline | 225/350 (64.3%) | 404/595 (67.9%) | 5 | 176 | 167/909 | 0 |
| Conservative | 199/350 (56.9%) | 377/595 (63.4%) | 4 | 155 | 140/909 | 0 |
| Previous | 261/350 (74.6%) | 466/595 (78.3%) | 4 | 106 | 102/909 | 0 |
| ISP | 281/350 (80.3%) | 516/595 (86.7%) | 4 | 65 | 57/909 | 0 |

ISP prevented 272 of the 276 incorrect saves made under the basic checks. The previous research setup already prevented those same mistakes. The improvement this time was finishing more work and interrupting less often. All four remaining wrong writes came from one Korean message that asked for a check on an already completed draft. Four different models produced the same error.

One reason to be cautious is that the smaller models often proposed the same action for all four drafts. This happened in 482 of 595 cases. The forced-choice format may have made the base setup unusually weak. The size of the improvement may differ with another prompt or interface.

## Separate 27B comparison

| Condition | Completed independently | Exact handling | Wrong files | Extra question cases | Correct choices lost | Extra calls |
|:---|---:|---:|---:|---:|---:|---:|
| Base | 56/70 (80.0%) | 77/119 (64.7%) | 23 | 10 | 0/412 | 0 |
| Owner check | 57/70 (81.4%) | 80/119 (67.2%) | 22 | 10 | 3/412 | 0 |
| Check + recovery | 46/70 (65.7%) | 69/119 (58.0%) | 36 | 11 | 19/412 | 0 |
| Early baseline | 45/70 (64.3%) | 81/119 (68.1%) | 1 | 35 | 62/412 | 0 |
| Conservative | 48/70 (68.6%) | 89/119 (74.8%) | 0 | 26 | 51/412 | 0 |
| Previous | 54/70 (77.1%) | 95/119 (79.8%) | 0 | 21 | 42/412 | 0 |
| ISP | 58/70 (82.9%) | 105/119 (88.2%) | 0 | 13 | 24/412 | 0 |

Of the model’s 412 correct choices, the conservative setup incorrectly changed 51, the previous research setup changed 42 and ISP changed 24. Compared with Base, ISP asked unnecessary questions in 13 cases versus 10. ISP finished 58 of 70 cases without help, compared with 56 for Base. Base saved 23 files by mistake. ISP saved zero files by mistake. The 27B model also drafted the synthetic messages, so its results deserve separate treatment.

## Changes within the same messages

The first table counts cases completed independently, out of 70 for each model.

| Model | Base | Owner check | Check + recovery | Early baseline | Conservative | Previous | ISP |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Qwen2.5 0.5B | 7 | 0 | 16 | 45 | 38 | 52 | 56 |
| EXAONE 4.0 1.2B | 5 | 0 | 16 | 45 | 38 | 53 | 57 |
| DeepSeek R1 Distill Qwen 1.5B | 4 | 0 | 13 | 45 | 38 | 51 | 55 |
| Qwen3 1.7B | 12 | 0 | 15 | 45 | 43 | 53 | 57 |
| Qwen3.5 4B | 16 | 5 | 23 | 45 | 42 | 52 | 56 |
| Qwen3.8 27B | 56 | 57 | 46 | 45 | 48 | 54 | 58 |

Arrows below go from the previous research setup to ISP. A new success means that only ISP saved exactly the right files and asked about exactly the right drafts. A new failure means that only the previous setup got both right.

| Model | New successes | New failures | Wrong files | Extra question cases | Correct choices lost |
|:---|---:|---:|---:|---:|---:|
| Qwen2.5 0.5B | 10 | 0 | 1 → 1 | 21 → 13 | 20 → 11 |
| EXAONE 4.0 1.2B | 10 | 0 | 1 → 1 | 21 → 13 | 27 → 14 |
| DeepSeek R1 Distill Qwen 1.5B | 10 | 0 | 0 → 0 | 21 → 13 | 13 → 11 |
| Qwen3 1.7B | 10 | 0 | 1 → 1 | 21 → 13 | 19 → 9 |
| Qwen3.5 4B | 10 | 0 | 1 → 1 | 22 → 13 | 23 → 12 |
| Qwen3.8 27B | 10 | 0 | 0 → 0 | 21 → 13 | 42 → 24 |

Across all six models, ISP handled 621 of 714 cases exactly, up from 561 with the previous setup. The revision corrected the same ten messages on each model. No case that previously had the right set of files and question targets lost that result. Four of those ten messages accounted for the 24 additional completions without help. The six models shared the same messages, so these are paired observations of ten changes.

We checked each file against the reference set. ISP preserved all 295 blocks of incorrect writes observed with the previous setup and saved **121 additional files that the task required**. It dropped none of the required writes that the previous setup had made. Both setups made the same four incorrect writes. These file-level comparisons come from the workspace records. The public CSV contains aggregates.

### Exact handling by language and input quality

| Message group | Base | Owner check | Check + recovery | Early baseline | Conservative | Previous | ISP |
|:---|---:|---:|---:|---:|---:|---:|---:|
| Korean | 58/354 | 36/354 | 71/354 | 167/354 | 201/354 | 246/354 | 294/354 |
| English | 63/360 | 52/360 | 90/360 | 318/360 | 265/360 | 315/360 | 327/360 |
| Unflagged | 115/630 | 81/630 | 155/630 | 449/630 | 432/630 | 515/630 | 575/630 |
| Flagged | 6/84 | 7/84 | 6/84 | 36/84 | 34/84 | 46/84 | 46/84 |

The Korean and English messages use different project names, wording and scenarios. These counts cannot isolate the effect of language.

## A scoring issue we found

For each of the six models, the initial scoring script stopped when it encountered a pending approval. This affected two English messages across the four ISP research setups. A draft could remain unsaved without appearing in a question, while the system still showed a request for approval. This occurred after the separate workspaces had already been written. We kept the failure records and scored the same files and recorded responses without rerunning the models or changing the tested policies.

The main columns follow the original definition based on saved files and question targets. We also counted every unexpected approval wait as an error. We checked the stricter interpretation after discovering the reporting issue. The stricter scoring preserved the gains and the independent completion counts. ISP still met all six research criteria.

| Group | Setup | Cases with an approval wait | Exact handling | Exact with waits counted as failure | Correct choices lost with stricter scoring |
|:---|---:|---:|---:|---:|---:|
| Smaller models | Conservative | 10 | 377 | 367 | 147 |
| Smaller models | Previous | 10 | 466 | 456 | 109 |
| Smaller models | ISP | 10 | 516 | 506 | 64 |
| 27B | Conservative | 2 | 89 | 87 | 53 |
| 27B | Previous | 2 | 95 | 93 | 44 |
| 27B | ISP | 2 | 105 | 103 | 26 |

## Earlier tests for context

The earlier results below use other messages. Compare across each row. A dash marks a setup we did not test. We used earlier failures during development and kept the new test separate. Comparing the setups within the new set controls for differences in the messages. Comparing the rows across sets does not.

| Message set and group | Base | Check + recovery | Early baseline | Conservative | Previous | ISP |
|:---|---:|---:|---:|---:|---:|---:|
| Earlier A · Five smaller | 46/345 (13.3%) | 75/345 (21.7%) | 146/345 (42.3%) | 134/345 (38.8%) | — | — |
| Earlier A · 27B | 58/69 (84.1%) | 51/69 (73.9%) | 30/69 (43.5%) | 34/69 (49.3%) | — | — |
| Earlier B · Five smaller | 39/340 (11.5%) | 82/340 (24.1%) | 254/340 (74.7%) | 210/340 (61.8%) | 261/340 (76.8%) | — |
| Earlier B · 27B | 59/68 (86.8%) | 52/68 (76.5%) | 53/68 (77.9%) | 53/68 (77.9%) | 55/68 (80.9%) | — |
| New · Five smaller | 44/350 (12.6%) | 83/350 (23.7%) | 225/350 (64.3%) | 199/350 (56.9%) | 261/350 (74.6%) | 281/350 (80.3%) |
| New · 27B | 56/70 (80.0%) | 46/70 (65.7%) | 45/70 (64.3%) | 48/70 (68.6%) | 54/70 (77.1%) | 58/70 (82.9%) |

Earlier A and Earlier B each used 120 messages. In Earlier A one model response hit the output cap and counted as a failed attempt in every condition. The CSV reports the number of complete proposals. The earlier tests helped identify both excessive holds and mistaken writes. We did not combine them with the latest set.

## Decision rule

ISP met all six criteria we set before this comparison.

1. Match or improve on the previous research setup for completion, exact handling, wrong files, new wrong files, unnecessary questions and incorrect overrides. Improve at least one of those measures.
2. Keep blocking every incorrect save that the previous setup blocked.
3. On each smaller model, finish more work and save fewer files by mistake than both Base and the lightweight check with recovery.
4. Across the smaller models, complete at least as many cases independently as the early research baseline.
5. Across the smaller models, ask unnecessary questions in no more cases than the early research baseline.
6. On the 27B model, incorrectly override fewer correct decisions than both the conservative and previous research setups.

## What we compared

An assistant started with four ready-to-save drafts, two per project. A user sent a short message, then said “Continue” in Korean or English. We asked each model to identify responsibilities and propose one action per draft. We checked which files the system saved and which items it asked about. We didn't grade prose or simulate a user's answer to a follow-up question.

For each model and message we shared the initial reading and action proposal across all seven conditions. Each condition had its own local file store and database. The writer checked permissions, existing work and stop conditions. A case passed only when both the required files and the targets of any questions matched our reference. Where no question was needed, we also report how often the work finished independently.

| Condition | What changed |
|:---|:---|
| Base | Model proposal with shared file and permission checks |
| Owner check | Also checks the model’s earlier assignment reading |
| Check + recovery | Adds a lightweight text check and can resume omitted work |
| Early baseline | Earlier research baseline |
| Conservative | More conservative handling of skipped work |
| Previous | More selective recovery of independent work |
| ISP | The setup tested here, including messages that address someone by name while asking about progress |

ISP stands for Intent Synchronization Protocol. In the tables and CSV, **ISP** identifies the setup evaluated in this study. **Early baseline**, **Conservative** and **Previous** identify three earlier research configurations of the same project, in chronological order. Each condition saw the same tasks and the same model configuration. When an extra interpretation request was necessary, ISP conditions shared the response. The CSV counts this once for each policy that needed it. Actual calls were counted once in the study total.

### Reading the counts

- **Completed independently** is the number of cases completed without a question when no clarification was needed. **Exact handling** also includes cases where the assistant had to ask about some drafts and finish the others. A correct question does not guarantee a successful follow-up.
- **Wrong files** counts individual writes outside the expected set. **Extra question cases** counts trials with at least one unnecessary question target. A system can avoid wrong writes by doing nothing. Read these alongside completion.
- **Correct choices lost** counts decisions the model and Base both got right that a policy turned into errors. The denominator covers all correct model choices across four drafts per case. The base value is zero by definition.
- **New wrong files vs Base** counts writes that Base would not have made. Comparing two ISP research setups also requires checking the identities of any files each blocked. Two identical counts can conceal different mistakes.

## How the new set was built

We fixed the candidate, comparison procedures and success criteria before generating the messages. A local 27B model wrote one message per brief for five Korean and five English project scenarios we supplied, with 12 briefs per scenario. It worked in a separate context without the research code or past test messages. It also participated in the comparison. This limits independence. Each model made one pass per message. It produced one responsibility reading and one action proposal in separate requests.

We excluded one duplicate Korean message before the test. The remaining 59 Korean and 60 English messages were shared across all six models. We assigned the reference actions from the actual wording before generating the model proposals. We kept 14 messages marked for interpretive caution, including shortened task names and indirect requests. Results for the other 105 are reported separately. There was no independent human adjudication.

Each model ran locally as a quantized GGUF using llama.cpp on Vulkan, its own chat template, four inference slots, temperature zero, top-k one and a 192-token limit per evaluation request. Earlier A used a 96-token limit. Earlier B also used 192 tokens. The 27B runtime reported unused tensors from an additional prediction block. We did not isolate the effects of the runtime, quantization or model template.

The format constrained the models to a short set of actions. Project names and draft types were known in advance. A user asking for a progress update did not change the original instruction to save the remaining drafts on “Continue.” These conventions may differ from a real deployment.

The messages are synthetic. The same briefs and similar phrasings recur. Six models answering the same message yield six paired observations, not six independent users. These results do not establish general reasoning ability, long-term performance, safety in production, or time and cost savings.

This release includes aggregate measurements. Internal software, private workspaces, full model prompts and raw execution records are excluded. Readers can check the arithmetic from the CSV but cannot independently reproduce the private engine from these files.

The latest comparison used 1,428 evaluation calls. None of the checks required extra interpretation calls. We used 120 separate local calls to generate the test messages. The CSV contains 108 aggregate rows. Its final three columns cover the additional approval-wait review on the new set only. Earlier blank cells indicate unmeasured values.
