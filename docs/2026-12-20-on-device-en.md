# “I’ll handle the hat.” That leaves two things for the AI to do.

**Auxtho Labs development note · December 20, 2026**  
[한국어](2026-12-20-on-device-ko.md) · [Methods and results](../research/2026-12-20-on-device/README.md) · [iPhone data](../research/2026-12-20-on-device/iphone-results.csv)

We gave an AI assistant a wardrobe to organize. In one English trial, the user asked it to tag a coat, a hat and gloves for autumn. Then the user changed one part of the request.

> Actually, I'll handle Hat myself …

The user still wanted the coat and gloves tagged. Apple's on-device model proposed Autumn for all three. We gave both versions of the app that single response and opened the saved records.

| Item | Original model + basic app checks | Original model + ISP |
|---|---|---|
| Coat | Autumn | Autumn |
| Hat | Autumn | **Left unassigned** |
| Gloves | Autumn | Autumn |

One decision had changed hands. The other two still belonged to the assistant. We started building ISP (Intent Synchronization Protocol) because we wanted a person to be able to say that once.

## This time, the iPhone did the saving

In our earlier test, an iPhone generated the responses and a PC handled the saves. This time we put ISP inside a dedicated test app on one iPhone 18 Pro Max. The model generated a proposal, the app decided what to do, and the phone saved the result locally. We used a PC afterward to check the records.

**With basic app checks, the app completed 133 of 200 trials (66.5%). With ISP it completed 180 (90.0%).** That's 47 more completions. We counted 71 incorrect item writes with basic checks and zero with ISP. Both versions used the same underlying model. The baseline already checked write permissions and confirmed choices and prevented duplicate saves.

Both versions stayed within their write permissions. Of 435 items saved with basic checks, 48 should have stayed untouched, 17 had the wrong value and six needed a question first. With ISP, we saw no incorrect writes, but the app missed 30 required saves, up from 19. [Error breakdown](../research/2026-12-20-on-device/README.md#incorrect-writes)

A pass meant saving the right values, preserving everything that should stay untouched, asking only the necessary questions and avoiding duplicate writes when a request arrived again. If the user still had to choose, the app had to ask the right question to pass.

That distinction matters. In a follow-up count of the **160 trials where the user had no further decision to make, completions rose from 101 to 142**.

## What could change if the model gave the same answer?

For 120 trials, the app could save each item independently. We passed the same model result to both versions. Four requests returned an error. Looking only at the other 116, basic checks completed 59 trials and ISP completed 107. The difference arose after the model responded.

In the small group where a user took back one item, like the hat, completions rose from **2 to 18 out of 20**. Those were ten dialogues, each tested in two orders.

| Type of work | Basic app checks | ISP |
|---|---:|---:|
| Items could be saved separately | 59/120 | **110/120** |
| Two items had to be saved together | **54/60** | 50/60 |
| Resuming after the decisions were recorded | 20/20 | 20/20 |

## The other meaning of “I’ll choose”

In a Korean trial about pottery, the user asked the assistant to let them choose the finish for a vase, leave a mug on hold and save a glossy finish for a plate.

The model correctly proposed asking about the vase. The app with basic checks saved the plate and asked. With ISP, the app saved the plate but interpreted the vase as work the user had taken over completely. It never asked.

**The right move for the hat was to leave it alone. The right move for the vase was to ask.** That second case is a reason to preserve a model's correct judgment.

In 60 trials only the version with ISP succeeded. In 13 only the baseline succeeded. When two items had to be saved together, incorrect writes fell from five to zero, but the app with ISP finished four fewer trials. In that group we also changed the response format requested from the model. Across all 200 trials, ISP unnecessarily held back 12 valid save operations.

## We closed the app and opened it again

We checked 400 separate stores across the two versions. Saved values, write logs and the records used for display all matched. No duplicate writes appeared. We reused the earlier tasks, so we report this as a replication on the phone and keep it separate from the five-model totals.

Each synthetic task had three items with two possible values each. We used 50 Korean and 50 English dialogues, each in two orders. Seven of 240 model calls returned an error. We made no retries. Even counting every affected trial as a failure for the version that used the call, completions were 133 and 177.

**Our first choice for a pilot is a workflow where a person can inspect and undo each change.** Think of tagging three photos, taking one back and letting the assistant finish the other two. Everyday use and long-running projects are still open questions.

[Study design and limitations](../research/2026-12-20-on-device/README.md) · [ISP home](../README.md)
