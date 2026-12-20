# ISP

**Every write passed the app’s permission checks. Why were 71 wrong?**

[English development note](docs/2026-12-20-on-device-en.md) · [한국어 개발노트](docs/2026-12-20-on-device-ko.md) · [Study design and data](research/2026-12-20-on-device/README.md)

At Auxtho Labs, we’re building ISP (Intent Synchronization Protocol), an on-device orchestrator for small language models. Before an app saves a proposed change, ISP checks whether the user still wants the app to make it. We plan to release ISP as a binary framework that developers can embed in iOS apps. This study used a research build.

## On one iPhone, the app finished 47 more tasks out of 200 with ISP

Apple’s on-device model generated the proposals. The app checked and saved them **on the same iPhone 18 Pro Max**. The test app completed **133 of 200 trials with basic app checks and 180 with ISP**. Completion rose from **66.5% to 90.0%**, a gain of 23.5 percentage points. We observed **71 incorrect item writes with basic checks and zero with ISP**.

![One iPhone, 200 paired trials. Basic app checks completed 133. ISP completed 180.](research/2026-12-20-on-device/iphone-results.png)

Both versions respected the app’s write permissions. With basic checks, **48 of 435 writes changed items that should have been left alone**. Another 17 saved an incorrect value and six saved a value when the app should have asked first. With ISP, the app missed 30 required saves, up from 19. [How we counted the errors](research/2026-12-20-on-device/README.md#incorrect-writes) · [Why this matters in a credit review](https://www.linkedin.com/feed/update/urn:li:activity:7540377138940768256/)

The credit memo is an illustration. The iPhone study used synthetic tasks outside finance. Consider one of the wardrobe tasks. The user asked the assistant to tag a coat, a hat and gloves for autumn. Then the user said they would handle the hat. The model still selected Autumn for all three.

| What the app saved from that same response | Model + basic app checks | Model + ISP |
|---|---|---|
| Coat | Autumn | Autumn |
| Hat | Autumn | **Left unassigned** |
| Gloves | Autumn | Autumn |

The app finished both remaining tasks without asking the user to repeat the change. When we reopened the app, the hat was still unassigned.

## Where the improvement came from

The strongest result came when the app could save each item separately. **Among 116 trials where both versions received the same valid model response, completion rose from 59 to 107.** This follow-up count excludes four model errors from the 120 independent-item trials.

| All 200 trials, including errors | Model + basic app checks | Model + ISP |
|---|---:|---:|
| Items could be saved separately | 59/120 | **110/120** |
| Some items had to be saved together | **54/60** | 50/60 |
| Resuming with decisions already recorded | 20/20 | 20/20 |

For linked items, ISP reduced incorrect writes from five to zero but finished four fewer trials. Across the full study, **13 trials passed only with basic checks**. These results point to a first pilot in apps where people can review and undo individual changes.

## How to read the numbers

- We used 100 synthetic conversations in Korean and English, each in two item orders. Each trial had three items with two possible values each. Both versions used the original model and the same permissions.
- Basic checks already covered permissions, confirmed choices and duplicate saves. For linked items, the requests to the model also differed. The [methods](research/2026-12-20-on-device/README.md) separate those trials.
- A pass required the right saves, no changes to protected items, the right questions and no duplicate writes. When a user choice was required, asking the right question was the endpoint. For the **160 trials that needed no further user decision**, completion rose from **101 to 142**.
- After reopening the app, we verified all 400 sets of saved values and display records. The test used one device and a dedicated research app. Broader reliability in everyday use remains open.

[Download iPhone counts](research/2026-12-20-on-device/iphone-results.csv) · [See the successes and failures](docs/2026-12-20-on-device-en.md)

## Earlier studies

**Five models, PC storage.** Across 1,000 paired trials, the app completed 509 with basic checks and 902 with ISP. An iPhone generated one model's responses, and a PC handled all saves. The fully on-device run above reused the Apple tasks. We report it separately. [Five-model comparison](research/2026-12-20-on-device/README.md#five-model-comparison-with-pc-storage)

**December 17, 2026 · Work in progress.** Five small local models finished 83 of 350 tasks without help using app checks with recovery and 281 with ISP. That study used different tasks and a different measure of completion. [Development note](docs/2026-12-17-when-a-name-is-not-an-assignment.md) · [Results and limitations](research/2026-12-17-work-in-progress/README.md)

## About this repository

This repository contains research results and an early workflow prototype. Its generated `index.html` is a historical example. The research engine and raw execution records remain private.

[Early workflow examples](docs/observed-reuse-traces.md) · [ISP history](https://auxtho.com/lineage/isp/)
