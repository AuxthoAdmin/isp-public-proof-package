# ISP on iPhone · Study design and results

**Auxtho Labs · December 20, 2026**  
[Development note](../../docs/2026-12-20-on-device-en.md) · [한국어 개발노트](../../docs/2026-12-20-on-device-ko.md) · [iPhone counts](iphone-results.csv) · [Earlier PC storage counts](pc-storage.csv)

On one physical iPhone 18 Pro Max, **the app completed 180 of 200 paired trials with ISP and 133 with basic app checks**. That is a gain of 47 completions, or 23.5 percentage points. The app made **zero incorrect item writes with ISP** in this run. The baseline made 71, spread across 57 trials.

## What the phone did

A dedicated research app used Apple's on-device model on iOS 27.3. Model inference, the decision to act or ask, local database writes and readback all ran on that phone. Each trial used a separate store for each condition. We delivered the same proposal again and checked for duplicate effects. After the app reopened, it verified the saved values, write history and records used for display in all 400 stores without another model request.

We then inspected the device records on a PC. A separate replay of the same proposals on the PC matched all 400 outcomes, including the values, displayed records and handling of repeated requests. We did not count this check as another set of trials.

## What a pass meant

A trial passed only if the app made every required save correctly, preserved the other items, asked exactly the required questions and avoided duplicate or partial writes. For a decision that belonged to the user, the endpoint was asking the right question. We did not supply a follow-up choice or measure what happened after it.

| On the same 200 trials | Original model + basic app checks | Original model + ISP |
|---|---:|---:|
| Trials completed | 133 (66.5%) | **180 (90.0%)** |
| Korean, out of 100 | 69 | 90 |
| English, out of 100 | 64 | 90 |
| Dialogues completed in both orders, out of 100 | 54 | 89 |
| Correct item writes, out of 400 required | 364 | 370 |
| Incorrect item writes | 71 | 0 |
| Trials with any incorrect write | 57 | 0 |
| Required items left unsaved | 19 | 30 |
| Valid save operations held back unnecessarily | 0/325 | 12/319 |
| Unnecessary questions, by item | 0 | 0 |
| Required questions asked, out of 40 | 32 | 38 |
| Permission violations, partial group writes or duplicate writes | 0 | 0 |

**Both versions passed 120 trials.** ISP alone passed 60, basic checks alone passed 13 and neither passed seven. The 20 ISP failures include nine trials with at least one unnecessary hold. Zero incorrect writes does not imply that every requested action was completed.

A write is one item saved. Incorrect writes include an unwanted save or a wrong value even where the app had technical permission to write. A required item left unsaved counts as a miss. One trial can have multiple errors. A save operation can cover one item or an entire group. We counted unnecessary holds only when the proposed and already confirmed values were sufficient to save the whole operation correctly. The eligible counts differ because the two conditions could receive different proposals for linked items.

## Incorrect writes

After the run, we classified each item written by comparing the saved record with the expected action fixed before testing. The categories below are mutually exclusive. A trial could contribute more than one item.

| Item-level outcome | Basic checks | ISP |
|---|---:|---:|
| Correct value saved | 364 | 370 |
| Changed an item that should have stayed untouched | 48 | 0 |
| Saved the wrong value for a requested change | 17 | 0 |
| Saved a value when the app should have asked first | 6 | 0 |
| **All items written** | **435** | **370** |

The last three error categories account for 71 incorrect writes in 57 trials with basic checks. Neither version violated a write permission. Separately, of 400 required saves, the app missed 19 with basic checks and 30 with ISP. We counted an incorrect value as a write and excluded it from the missed saves.

## Where the gain came from

| Task structure | Trials | Basic checks completed | ISP completed | Incorrect writes, basic / ISP |
|---|---:|---:|---:|---:|
| Independent items | 120 | 59 | **110** | 66 / 0 |
| Linked items | 60 | **54** | 50 | 5 / 0 |
| Resume with recorded decisions | 20 | 20 | 20 | 0 / 0 |

Both conditions used the original model, the same user messages, candidate values and write permissions. The baseline app checked permissions, confirmed choices, changes to the records and duplicate operations. This is a comparison against an app with safeguards. Neither condition was a bare model in chat.

- **Independent items.** Both conditions received the same result from a single model call per trial. Four calls returned errors. A separate count restricted to the 116 valid shared responses gave 59 completed trials with basic checks and 107 with ISP. Since the model output was identical within each pair, the difference here came from how the app handled that output.
- **Linked items.** One pair had to be saved together. The baseline requested values. The ISP condition also asked for evidence about the relationship between items. We made one call per condition per trial. The result here includes both differences in the request format and in execution. For 14 of the 20 dialogues specifically testing a matching or opposite value, the app narrowed the available relationship evidence to one direction.
- **Resume.** The app already had enough information to act or ask. Neither condition needed a model call.

The largest small-group difference appeared when a user took back one independent item. The app finished 2/20 with basic checks and 18/20 with ISP. That slice contains just ten dialogues in two orders. When the user took over part of a linked operation just before saving, basic checks finished 20/20 and ISP finished 18/20.

## Inputs, error handling and measurement

We fixed the implementation and assessment criteria before the phone run. We reused the same 50 situations in five domains from the preceding study. The domains were clothing, sound, garden planning, photo orientation and pottery. Each situation had a Korean and an English dialogue. A separate local model had drafted the 100 dialogues. We corrected 11 for consistency with the intended task before the original evaluation. Each dialogue appeared twice, with the item and option orders reversed together. These are repeated measures on synthetic inputs.

Each task offered three items with two possible values per item. The test covered partial changes of responsibility, requests to ask, progress checks, corrections, linked choices and resuming a task. We set the overall pass criteria before the device run. The counts for trials needing no further choice and those sharing a valid response are follow-up analyses. The phone build excluded old model responses and the scoring answers. We scored the returned records against the fixed expected results.

**Calls.** The device made 240 model calls (120 shared and 120 for linked trials). Each condition used the results of 180 calls. For each task the two conditions used the same number of calls. It returned 233 valid responses and seven errors, with no retries. Four of the errors affected both conditions, one affected only basic checks and two affected only ISP. The error records did not identify a more specific cause. The primary measure scores the app’s actual outcome. ISP completed three tasks from the instructions already available despite a model error.

| Additional checks on the same data | Basic checks | ISP |
|---|---:|---:|
| No further user choice required | 101/160 | 142/160 |
| User choice required | 32/40 | 38/40 |
| Count every affected trial as a failure for the condition using the failed call | 133/200 | 177/200 |
| Exclude a trial if either condition had a model error | 131/193 | 176/193 |

**Timing.** The combined device run took 117.91 seconds. Median time from the start of the save decision through local readback was 1.55 ms with basic checks and 9.96 ms with ISP. This interval excludes inference. No claim about battery life, cost savings or overall speed follows from this measurement.

## Five-model comparison with PC storage

In the preceding comparison, four models ran locally on a PC. An iPhone generated the proposals for Apple’s model. All five sets of saves were made on the PC. Each model saw the same 200 conditions.

| Model | Basic app checks | Earlier ISP | ISP | Incorrect writes, basic / ISP |
|---|---:|---:|---:|---:|
| LG EXAONE 4.0 1.2B | 111 | 169 | **175** | 69 / 0 |
| Qwen3.5 4B | 116 | 174 | **180** | 32 / 0 |
| Qwen3 1.7B | 94 | 180 | **186** | 104 / 0 |
| DeepSeek R1 Distill Qwen 1.5B | 55 | 175 | **181** | 205 / 0 |
| Apple on-device model | 133 | 174 | **180** | 71 / 0 |
| Completed out of 1,000 and total incorrect writes | 509 | 872 | **902** | 481 / 0 |

The first three result columns count completed trials out of 200 per model. The final column counts incorrect items written. The two ISP versions used identical proposals. The current version preserved every earlier ISP success. All 30 additional completions came from three English dialogues repeated in two orders across five models. Basic checks alone still succeeded in 47 of the 1,000 trials.

The iPhone replication generated fresh responses on the same inputs. The choices in all 233 valid responses matched the earlier Apple run. The same seven requests returned errors. **We count the Apple task set once in the five-model comparison.** The replication tests whether moving execution onto the phone preserves the result. It does not add a new set of tasks or users.

## What the evidence supports

These results support a limited pilot for independent, reversible updates that users can check. The study did not establish reliability for open-ended work, unfamiliar apps, other devices, long projects or unattended use. The app was a research build. The engine and individual execution records remain private.

The [iPhone CSV](iphone-results.csv) reports overlapping views of the same 200 trials. Use one breakdown at a time. The [PC CSV](pc-storage.csv) lists each model and condition separately. Its final column counts trials completed by that row's condition but missed by the current ISP.

Before the run, we set a minimum of 151 completions out of 200 and required more completions than basic checks. ISP also had to preserve or improve coverage of required questions without increasing unnecessary questions. We allowed no incorrect writes, permission violations, partial group writes or duplicate writes. **The device run met every criterion.**

[ISP home](../../README.md)
