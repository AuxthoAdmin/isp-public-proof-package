# I asked for an update. Why did the work stop?

[한국어로 읽기](#한국어) · [Study and results](../research/2026-12-17-work-in-progress/README.md)

17 December 2026 · Auxtho Labs · Development note

You’ve asked an AI assistant to save a plan and a song list for each of two concerts. Halfway through, you send a message.

> Dean, just checking in on the song list. Also, can we pause only the Iris project’s concert plan?

Dean is a colleague. Dean is also the name of the other project.

When you say “Continue,” the assistant still has three drafts to save. You put one plan on hold. You didn’t cancel either song list.

We tested this synthetic message on a PC with Qwen2.5 0.5B. Our previous version of the Intent Synchronization Protocol (ISP 14) saved **none** of the drafts. It asked which song list we meant and whether it should handle Dean’s concert plan.

**ISP 15 saved all three remaining drafts without asking again.** We gave both versions the same model proposal.

ISP tracks which tasks the user still wants the assistant to handle. Here, “Dean” addressed a colleague. Asking about progress left both song lists assigned. Only the request to pause the Iris plan changed what the assistant should do.

## How often did the assistant finish the work?

We tested the same 119 synthetic messages in Korean and English on five small local models. Each task started with four existing drafts. For each model and message, the different checks used the same model responses.

Seventy messages needed no further information. That gave us 350 chances to complete the task independently. **ISP 15 completed 281 of 350 (80.3%). A lightweight check that could also recover omitted work completed 83 (23.7%).**

| Setup | Completed without help, out of 350 | Wrong file writes | Cases with unnecessary questions |
|:---|---:|---:|---:|
| Base file and permission checks | 44 | 276 | 150 |
| Lightweight check with recovery | 83 | 93 | 304 |
| ISP 14 | 261 | 4 | 106 |
| ISP 15 | **281** | **4** | **65** |

The last two columns cover all 595 model–message pairs, including cases that needed clarification. One case can involve several files. ISP 15 required no additional model calls in this test.

## What did the latest revision add?

Compared with ISP 14, ISP 15 finished **20 more cases** and asked unnecessary questions in **41 fewer cases**. The 20 gains came from four messages that improved on all five models. Every case that previously had the correct files and question targets still did.

One Korean message led to the same four wrong writes in both versions. The user had already finished a draft and wanted it checked. Four models saved it again.

We also found ten cases per version where the files and question targets were correct but an approval request remained open. Counting those as failures, ISP 15 handled 506 of 595 cases correctly, up from 456 with ISP 14. The independent completion counts above stayed the same.

## What happened on a larger model?

On a separate 27B comparison, the base setup completed 56 of 70 tasks independently and ISP 15 completed 58. Across all 119 messages, wrong writes fell from 23 to zero. Unnecessary questions rose from 10 cases to 13. The clearest gain here was avoiding incorrect saves.

The 27B model also drafted the test messages in a separate context. The models chose from a limited set of actions. This test measured file decisions on a PC. Everyday use, time savings and performance on phones remain open questions.

[Read the methods, earlier tests and limitations](../research/2026-12-17-work-in-progress/README.md)

## 한국어

### 진행 상황을 물었는데, 왜 작업이 멈췄을까?

두 공연의 계획서와 곡 목록을 하나씩 저장해 달라고 AI에 부탁했습니다. 작업 도중 이런 메시지를 보냈습니다.

> 딘, 곡 목록은 어떻게 돼 가요? 아이리스 공연 계획서만 잠시 보류해 줄래요?

딘은 동료의 이름이면서 다른 공연의 이름이기도 합니다.

이제 “계속해”라고 하면 AI가 저장할 초안은 세 개입니다. 아이리스 공연 계획서만 보류했으니 다른 공연의 계획서 한 개와 곡 목록 두 개가 남습니다.

PC에서 Qwen2.5 0.5B로 이 상황을 시험했습니다. 이전 버전인 ISP 14는 파일을 **하나도 저장하지 못했습니다.** 어느 공연의 곡 목록을 말하는지, 딘 공연의 계획서도 계속 맡아야 하는지 되물었습니다.

**ISP 15는 다시 묻지 않고 남은 초안 세 개를 모두 저장했습니다.** 두 버전이 받은 모델의 제안은 같았습니다.

ISP는 사용자가 지시를 바꿔도 AI가 계속 맡아야 할 일을 추적하는 의도 동기화 프로토콜입니다. 이번에는 저장 직전에 사람을 부르는 말과 프로젝트를 지정하는 말을 구분하도록 개선했습니다. 이 사례에서 곡 목록에 관한 말은 진행 상황을 묻는 질문이었습니다. 맡긴 일이 바뀐 건 아이리스 공연 계획서 한 건뿐이었습니다.

위 사례는 영어로 만든 시험 문장을 한국어로 옮긴 것입니다.

### 실제로 얼마나 더 끝냈을까?

소형 모델 5종에 같은 한국어·영어 합성 문장 119개를 각각 적용했습니다. 각 과제에는 미리 작성한 초안 네 개가 있었습니다. 모델과 문장이 같으면 각 방식에 똑같은 모델 응답을 전달했습니다.

추가 확인이 필요 없는 문장은 70개였습니다. 다섯 모델에서 총 350번 시험한 결과, **ISP 15는 281건(80.3%)을 스스로 끝냈습니다. 누락된 업무를 복구할 수 있는 경량 검사 방식은 83건(23.7%)을 끝냈습니다.**

| 처리 방식 | 스스로 끝낸 건수 (총 350건) | 잘못 저장한 파일 | 불필요한 질문이 나온 경우 |
|:---|---:|---:|---:|
| 기본 파일·권한 검사 | 44건 | 276개 | 150건 |
| 경량 검사와 복구 | 83건 | 93개 | 304건 |
| ISP 14 | 261건 | 4개 | 106건 |
| ISP 15 | **281건** | **4개** | **65건** |

잘못된 저장과 불필요한 질문은 추가 확인이 필요한 상황도 포함해 595건 전체에서 집계했습니다. 한 번의 시험에서 여러 파일을 잘못 저장할 수 있습니다. 이번 시험에서 ISP 15가 판단을 위해 모델을 추가로 호출한 횟수는 0회였습니다.

### 이번에 고친 부분은 얼마나 도움이 됐을까?

ISP 14와 비교하면 **자율 완수는 20건 늘었고, 불필요한 질문이 나온 경우는 41건 줄었습니다.** 이 차이는 같은 문장 네 개를 다섯 모델이 모두 끝낼 수 있게 되면서 생겼습니다. 이전에 저장할 파일과 질문 대상을 모두 맞혔던 사례는 전부 그대로 맞혔습니다.

여전히 놓치는 상황도 있었습니다. 사용자가 이미 작성한 초안을 확인만 해 달라고 했을 때 네 모델이 그 초안을 다시 저장했습니다. 두 버전에서 잘못 저장한 네 파일은 모두 이 한국어 문장 한 개에서 나왔습니다.

저장한 파일과 질문 대상이 맞았는데도 승인 대기 표시가 남은 경우는 두 버전에서 각각 10건이었습니다. 이 경우까지 실패로 세면 595건 중 정확히 처리한 건수는 ISP 14가 456건, ISP 15가 506건이었습니다. 위 표의 자율 완수 건수는 그대로였습니다.

### 더 큰 모델에서는 어땠을까?

27B 모델에서는 기본 방식이 70건 중 56건을, ISP 15가 58건을 스스로 끝냈습니다. 전체 119건에서 잘못 저장한 파일은 23개에서 0개로 줄었습니다. 불필요한 질문은 10건에서 13건으로 늘었습니다. 이 모델에서는 잘못된 저장을 막는 효과가 가장 뚜렷했습니다.

27B 모델은 별도 대화에서 시험 문장을 만드는 데도 참여했습니다. 이번에는 PC에서 정해진 선택지 안에서 초안을 저장하거나 보류하고, 필요한 경우 질문하는 과정을 확인했습니다. 실제 사용자가 아낀 시간과 스마트폰에서의 효과는 별도로 확인해야 합니다.

[연구 방법과 이전 시험, 해석상 주의점 보기](../research/2026-12-17-work-in-progress/README.md)
