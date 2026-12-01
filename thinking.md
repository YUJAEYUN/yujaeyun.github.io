---
layout: post
title: Thinking
permalink: /thinking
stage: budding
created: 2026-12-01
modified: 2026-12-01
---

AI가 코드를 많이 쓰는 환경보다, **믿고 맡길 수 있는 환경**을 어떻게 만드는지에 관심이 있습니다. 에이전트가 설계·구현·테스트까지 해내는 지금, 사람은 어디에 있어야 하고 무엇을 배워야 하는지 실제 프로젝트로 확인해 보고 있습니다.

<p class="legend">표시 읽는 법 — 🌱 씨앗: 막 떠오른 생각 · 🌿 자라는 중: 정리 중이며 크게 고칠 수 있음 · 🌳 정리됨: 거의 완성. 각 생각 아래의 <b>확신</b>은 직접 확인한 정도입니다. 틀렸다고 확인되면 고쳐 쓰고 수정일을 바꿉니다.</p>

---

## 지금 (Now)

<p class="now-updated">마지막 업데이트 2026-12-01</p>

- 하나증권 영업 부서에서 만든 에이전트 파이프라인을 매일 운영하고 있습니다.
- [Dartness](projects/dartness)로 에이전트 위임 정책과 공시 해석 경계를 실험하고 있습니다. 다음 목표는 정확도와 사람 개입 시간을 숫자로 재는 것입니다.
- 서브에이전트에 도구 권한을 실제로 나눠 주는 방법(샌드박스, 도구별 권한 확인)을 찾고 있습니다.

---

## 지금은 이렇게 봅니다

### 신뢰성은 모델이 아니라 구조의 속성이다
<span class="claim-meta">🌳 정리됨 · 확신: 높음 — 매일 운영하며 확인</span>

AI가 항상 옳게 판단하길 기대하지 않고, 틀려도 시스템 전체의 실패로 번지지 않게 설계합니다. 오류를 줄이는 구조, 오류를 발견하는 구조, 놓친 오류의 영향을 제한하는 구조는 각각 다른 일입니다. [법인 뉴스 이슈 트래커](projects/issue-tracker)에서 에이전트가 도는 단계는 저장소 읽기 권한만 갖고, 입력과 판정 결과의 개수가 어긋나면 결과 파일을 만들지 않습니다.

### 지시보다 실행 가능한 제약이 지켜진다
<span class="claim-meta">🌳 정리됨 · 확신: 높음 — Dartness CI로 적용</span>

AGENTS.md에 "하지 마라"라고 적는 것과 시스템이 그 행동을 막는 것은 다릅니다. 제약의 강도는 대략 이렇게 나뉜다고 봅니다.

1. **지시** — 프롬프트, AGENTS.md
2. **안내된 실행** — 스킬, 템플릿, 표준 절차
3. **자동 탐지** — 린트, 테스트, 정적 분석
4. **강제 관문** — CI, 필수 검사, 상태 전이 제한
5. **구조로 불가능하게** — 타입, DB 제약, 권한, 좁은 인터페이스

어기면 피해가 큰 규칙일수록 아래 단계로 옮기고, 모든 규칙을 가장 강하게 강제하지는 않습니다. [Dartness](projects/dartness)에서는 검사 우회가 새로 생기면 CI가 막고, 공시를 해석하는 에이전트의 응답 형식에는 금액 필드가 아예 없습니다.

### 추론이 필요한 일만 에이전트에게 맡긴다
<span class="claim-meta">🌳 정리됨 · 확신: 높음 — 세 프로젝트에서 반복</span>

설계할 때 묻는 질문은 "AI가 할 수 있는가?"가 아니라 "이 일에 추론이 필요한가?"입니다. 수집·계산·스키마 검증은 일반 코드로, 의미 해석과 애매한 판단만 에이전트로 보냅니다. [MMF 수익률 취합](projects/mmf-automation)은 처음에 LLM이 거의 다 했지만, 운영해 보니 양식이 거의 바뀌지 않아 LLM을 점점 덜어내고 있습니다.

### 컨텍스트를 나누는 것과 권한을 나누는 것은 다르다
<span class="claim-meta">🌿 자라는 중 · 확신: 중간 — 한 번 확인, 해결은 못 함</span>

서브에이전트에 대화를 넘기지 않으면 판단은 독립적으로 할 수 있습니다. 하지만 그 서브에이전트가 무엇을 읽고 쓸 수 있는지는 별개 문제입니다. 권한을 실제로 막지 못했다면 "읽기 전용"은 행동 지침일 뿐이라고 기록합니다.

### 하네스는 넣는 것보다 빼는 판단이 어렵다
<span class="claim-meta">🌱 씨앗 · 확신: 가설 — 아직 제거 실험을 하지 않음</span>

하네스는 현재 모델과 목표 환경 사이의 오차를 줄이는, 계속 바뀌는 시스템이라고 봅니다. 모델이 부족해서 넣은 장치와 모델과 상관없이 지켜야 해서 넣은 장치를 구분해야 무엇을 뺄 수 있는지 보입니다. → [글 읽기](posts/when-to-remove-harness)

---

## 붙잡고 있는 질문

결론을 미리 정해 두지 않은 질문들입니다. "그래도 결국 사람이 판단해야 한다"는 답으로 쉽게 돌아가지 않으려고 합니다.

- **사람의 기술적 개입은 실제로 얼마나 필요한가?** 같은 요구사항을 AI 완전 자율과 사람 검토 포함으로 나눠 만들면 정확성·비용·속도에 차이가 날까요?
- **AI를 최대한 쓰면서 숙련도도 쌓을 수 있는가?** AI가 해결한 문제와 내가 이해하게 된 문제는 다릅니다. → [글: HITL vs HOTL](posts/hitl-vs-hotl)
- **에이전트끼리 결정을 이어 가면 목표에서 멀어지지 않는가?** 앞 에이전트의 추정이 다음 에이전트에게 확정된 요구사항으로 넘어가면, 테스트가 모두 통과해도 처음 목표와 어긋날 수 있습니다.
- **같은 AI가 구현과 테스트를 모두 쓰면 검증이 독립적인가?** 누가 검증하는지보다 무엇을 근거로 검증하는지가 더 중요하다고 보고 있습니다.
- **하네스의 효과를 어떻게 증명하는가?** 도입했다는 사실이 아니라 어떤 오류가 줄었고 사람 개입이 얼마나 줄었는지로 보여야 하고, 장치를 뺐을 때도 함께 재야 합니다.

---

## 레퍼런스를 다루는 방식

경험이 부족한 만큼, 충분한 자본과 시행착오를 거친 조직의 기술 블로그와 연구를 많이 읽습니다. 다만 빅테크가 썼다는 사실만으로 제 프로젝트에도 맞다고 보지 않습니다. 레퍼런스를 그대로 따라 하는 것도 또 다른 판단 위임이기 때문입니다.

**레퍼런스 → 가설 → 실험 → 경험.** 읽은 내용을 제 프로젝트에서 검증할 가설로 바꾸고, 실제로 돌려 본 결과만 제 경험으로 남기려고 합니다.

### 읽고 있는 것

- [OpenAI — Harness Engineering](https://openai.com/index/harness-engineering/)
- [Anthropic — Harness design for long-running apps](https://www.anthropic.com/research/harness-design-long-running-apps)
- [Anthropic — Demystifying evals for AI agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
- [Anthropic — How AI assistance impacts the formation of coding skills](https://www.anthropic.com/research/AI-assistance-coding-skills)
- ["I'm Not Reading All of That" — 코딩 에이전트를 쓰는 개발자의 인지적 참여](https://arxiv.org/abs/2603.14225)
- [Birgitta Böckeler — Harness engineering](https://martinfowler.com/articles/harness-engineering.html)
- [카카오페이 — 멀티 에이전트 기반 AI 코드 리뷰어 jorgit](https://tech.kakaopay.com/post/multi-agent-ai-code-reviewer-jorgit/)
- [뱅크샐러드 — AI 코딩 시대의 DDD](https://blog.banksalad.com/tech/banksalad-ddd-in-ai-era/)

---

## 글

{% for post in site.posts %}
- {% include stage.html stage=post.stage %} [{{ post.title }}]({{ post.url | relative_url }}) <span class="legend">· 수정 {{ post.modified | default: post.date | date: "%Y-%m-%d" }}</span>
{% endfor %}
