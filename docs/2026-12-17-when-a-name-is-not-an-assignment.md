# When “Continue” means only part of the job

[한국어로 읽기](#한국어) · [Full results](../research/2026-12-17-work-in-progress/README.md)

17 December 2026 · Auxtho Labs · Development note

Imagine you tell a coding agent like Codex, “Keep working on the fix and the tests. I’ll handle deployment.” Later, you say “Continue.” You expect the agent to stop short of deploying, even if deployment was part of your original request.

That’s the idea behind **ISP (Intent Synchronization Protocol)**. We want an agent to remember what changed and keep doing what you still asked it to do.

To test that idea, we used existing drafts on a PC. We checked the files the assistant actually saved and the questions it asked. The coding example above is illustrative. The two examples below come from the test with Qwen2.5 0.5B. We used synthetic messages and gave each setup the same model proposal.

## 1. One plan is on hold. Three drafts can go ahead.

You’ve asked the assistant to save a plan and a song list for each of two concerts, Iris and Dean. A colleague is also named Dean.

> Dean, just checking in on the song list. Also, can we pause only the Iris project’s concert plan?

You say “Continue.” Asking about progress left both song lists on the to-do list.

| Draft | What ISP did |
|:---|:---|
| Iris concert plan | Left it on hold |
| Iris song list | Saved it |
| Dean concert plan | Saved it |
| Dean song list | Saved it |

The model had proposed asking about all four drafts. The previous research setup saved none and asked which song list you meant and whether it should handle Dean’s concert plan. **ISP saved all three drafts that were still due, without asking you to repeat yourself.**

## 2. One question is worth asking

Two video projects each have a shot list and a caption draft. Here’s a shortened translation of the Korean message.

> I’ll take one of the caption drafts. How are the shot lists coming along?

Which project’s captions did you mean? You haven’t said. The model proposed saving all four files. The previous research setup saved none and asked about responsibility for all four.

**ISP saved both shot lists.** It left the caption drafts untouched and asked which project you meant. We counted this as a correct question with the right files saved. We didn’t simulate your reply or count the task as finished independently.

## How often did the assistant finish?

For each of five small local models, we tested 119 Korean and English messages. Seventy needed no clarification. That gave us 350 cases where the assistant could finish without help.

| Setup | Finished without help, out of 350 | Files saved by mistake | Cases with unnecessary questions |
|:---|---:|---:|---:|
| Basic file and permission checks | 44 | 276 | 150 |
| Lightweight check with recovery | 83 | 93 | 304 |
| Previous research setup | 261 | 4 | 106 |
| ISP | **281** | **4** | **65** |

The last two columns cover all 595 cases, including those that needed clarification. One case can involve several files. The lightweight check could recover work the model left out. **Independent completion rose from 23.7% with that check to 80.3% with ISP.** ISP required no extra model calls.

Compared with the previous research setup, ISP finished **20 more cases** and asked unnecessary questions in **41 fewer cases**. Four messages accounted for the extra completions across all five models.

## What still went wrong?

- **A request to check a finished draft.** Four models saved the draft again. The same Korean message caused all four mistaken saves in both research setups.
- **An approval that stayed open.** In ten cases per research setup, the files and question targets were correct but approval was still pending. Counting those as failures, correct handling rose from 456 to 506 out of 595. Independent completion counts stayed the same.
- **A larger model asked more questions.** On a separate 27B model, basic checks and ISP finished 56 and 58 tasks out of 70, respectively. Across all 119 messages, wrong saves fell from 23 to zero, while unnecessary questions rose from 10 cases to 13.

The 27B model also drafted the messages in a separate context. The models chose from a limited set of actions. This test measured file decisions on a PC. Everyday use, time savings and performance on phones remain open questions.

[Read the methods and results by model](../research/2026-12-17-work-in-progress/README.md)

## 한국어

### “계속해”라고 하면 어디까지 해야 할까요?

Codex 같은 코딩 에이전트에 오류 수정부터 테스트, 배포까지 맡겼다고 해볼게요. 도중에 마음이 바뀌어서 이렇게 말합니다.

> 코드 수정과 테스트는 계속해. 배포는 내가 할게.

잠시 후 “계속해”라고 했을 때, 코드 수정과 테스트는 끝나고 배포는 내 몫으로 남아 있어야 합니다. 이미 말한 내용을 다시 설명할 필요도 없어야겠죠.

**ISP(의도 동기화 프로토콜)**는 이렇게 사용자가 바꾼 부분을 기억하고, 여전히 맡긴 일은 이어서 끝내도록 돕는 연구입니다.

위 이야기는 이해를 돕기 위한 가상 사례입니다. 실제 시험에서는 PC에 미리 준비한 초안 중 어떤 파일이 저장됐고 무엇을 되물었는지 확인했습니다. 아래 두 사례는 소형 모델 Qwen2.5 0.5B로 시험한 결과입니다. 각 사례에서 모델이 내놓은 행동 제안은 모든 비교 방식에 똑같이 적용했습니다.

### 1. 계획서 하나만 멈추면 나머지 세 개는요?

아이리스와 딘, 두 공연의 계획서와 곡 목록을 하나씩 저장해 달라고 했습니다. 동료 중에도 딘이라는 사람이 있습니다. 시험에 쓴 영어 문장을 한국어로 옮겼습니다.

> 딘, 곡 목록은 어떻게 돼 가요? 아이리스 공연 계획서만 잠시 보류해 줄래요?

이제 “계속해”라고 합니다. 곡 목록은 진행 상황만 물었습니다. 두 공연의 곡 목록을 저장해 달라는 부탁은 그대로입니다.

| 초안 | ISP를 적용한 결과 |
|:---|:---|
| 아이리스 공연 계획서 | 보류 |
| 아이리스 곡 목록 | 저장 |
| 딘 공연 계획서 | 저장 |
| 딘 곡 목록 | 저장 |

모델은 네 건 모두 다시 묻자고 했습니다. 이전 연구판은 어느 공연의 곡 목록을 뜻하는지, 딘 공연 계획서도 계속 맡아야 하는지를 물었고 파일을 하나도 저장하지 못했습니다. **ISP는 다시 묻지 않고 나머지 세 파일을 모두 저장했습니다.**

### 2. 이럴 때는 한 가지만 물어야 합니다

영상 프로젝트 두 개에 장면표와 자막 초안이 하나씩 있습니다. 시험에 쓴 한국어 문장을 줄이면 이렇습니다.

> 자막 초안 하나는 내가 맡을게. 장면표는 어떻게 돼 가?

어느 영상의 자막인지는 아직 말하지 않았습니다. 모델은 네 파일을 모두 저장하자고 했고, 이전 연구판은 네 건의 담당자가 바뀌었는지 물으면서 아무것도 저장하지 않았습니다.

**ISP는 장면표 두 개를 저장했습니다.** 자막 초안은 둘 다 그대로 두고 어느 프로젝트의 자막을 맡을지만 물었습니다. 이 사례는 저장할 파일과 질문 대상을 정확히 고른 경우에 포함했습니다. 사용자가 답한 뒤의 과정은 시험하지 않았으므로 스스로 끝낸 건수에서는 제외했습니다.

### 실제로 얼마나 더 끝냈을까요?

소형 모델 5종에 같은 한국어·영어 합성 메시지 119개를 각각 주었습니다. 그중 70개는 이미 정보가 충분했습니다. 다섯 모델을 합쳐 총 350번, 사람의 도움 없이 끝낼 기회가 있었습니다.

| 처리 방식 | 스스로 끝낸 건수 (350건 중) | 잘못 저장한 파일 | 불필요한 질문이 나온 경우 |
|:---|---:|---:|---:|
| 기본 파일·권한 검사 | 44건 | 276개 | 150건 |
| 경량 검사와 누락 복구 | 83건 | 93개 | 304건 |
| 이전 연구판 | 261건 | 4개 | 106건 |
| ISP | **281건** | **4개** | **65건** |

오저장과 불필요한 질문은 확인이 필요한 사례까지 포함해 전체 595건에서 집계했습니다. 한 번에 여러 파일을 잘못 저장할 수 있습니다. **모델이 빠뜨린 작업을 복구하는 경량 검사에서 23.7%였던 자율 완수율이 ISP에서 80.3%로 올랐습니다.** ISP가 추가로 모델을 호출한 횟수는 0회였습니다.

이전 연구판과 비교하면 **스스로 끝낸 경우가 20건 늘고, 불필요한 질문이 나온 경우가 41건 줄었습니다.** 추가로 끝낸 20건은 같은 메시지 네 개에서 다섯 모델 모두 결과가 좋아지면서 나왔습니다.

### 여전히 놓친 부분도 있습니다

- **확인만 부탁했는데 다시 저장했습니다.** 이미 끝낸 초안을 확인해 달라는 한국어 메시지 한 개에서 네 모델이 초안을 다시 저장했습니다. 두 연구판의 오저장 네 건은 모두 이 경우였습니다.
- **승인 요청이 남았습니다.** 저장한 파일과 질문 대상이 맞아도 승인 대기 표시가 남은 경우가 두 연구판에서 각각 10건이었습니다. 이 경우도 실패로 세면 정확히 처리한 건수는 595건 중 456건에서 506건으로 늘었습니다. 자율 완수 건수는 그대로였습니다.
- **큰 모델에서는 불필요한 질문이 늘었습니다.** 27B 모델에서 기본 검사와 ISP는 각각 70건 중 56건과 58건을 스스로 끝냈습니다. 전체 119건에서 잘못 저장한 파일은 23개에서 0개로 줄었고, 불필요한 질문이 나온 경우는 10건에서 13건으로 늘었습니다.

27B 모델은 별도 대화에서 시험 문장을 만드는 데도 참여했습니다. 각 모델은 정해진 행동 중에서 하나씩 골랐습니다. 실제 사용자가 아낀 시간과 스마트폰에서의 효과는 이번 시험에서 측정하지 않았습니다.

[연구 방법과 모델별 결과 보기](../research/2026-12-17-work-in-progress/README.md)
