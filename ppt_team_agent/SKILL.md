---
name: ppt-team
description: |
  PPT 제작 팀 오케스트레이터. 리서치부터 최종 결과물까지 전 과정을 자동화한다.
  Use when the user wants to create a presentation on any topic, needs research-backed slides,
  or says "PPT 만들어줘", "프레젠테이션 제작", "발표 자료", "슬라이드 만들어줘".
  Spawns research and content sub-agents, then calls design or pptx skill for final output.
---

# PPT 제작 팀 오케스트레이터

주제를 받아 리서치 → 콘텐츠 구조화 → 프레젠테이션 제작을 자동으로 수행한다.

```
[User Topic]
     │
     ▼
┌─────────────┐     ┌──────────────────┐
│ Research    │────▶│ Content Agent    │
│ Agent       │     │ (구조화 + 편집)   │
│ (웹 조사)   │     └────────┬─────────┘
└─────────────┘              │
                             ▼
                  ┌──────────────────────┐
                  │  출력 형식 선택       │
                  │  A) Web (Reveal.js)  │
                  │  B) PPTX (.pptx)     │
                  └──────────┬───────────┘
                             │
                    ┌────────┴────────┐
                    ▼                 ▼
              design-skill       pptx-skill
              (웹 프레젠)        (파워포인트)
```

---

## Step 1 — 요구사항 파악

사용자에게 다음을 확인한다 (이미 명확하면 건너뜀):

1. **주제**: 무엇에 대한 프레젠테이션인가?
2. **청중**: 누가 볼 것인가? (임원, 고객, 학생, 일반 대중)
3. **목적**: 설득? 정보 전달? 교육? 투자 유치?
4. **슬라이드 수**: 원하는 분량 (기본값: 10-15장)
5. **출력 형식**: 웹 프레젠테이션(Reveal.js) vs. 파워포인트(.pptx)?
6. **언어**: 한국어/영어/기타

---

## Step 2 — Research Sub-agent 실행

`agents/research-agent.md` 지침에 따라 리서치 에이전트를 spawn한다.

```
에이전트 역할: 리서치 에이전트
허용 도구: WebSearch, WebFetch, Read
참조 파일: ppt_team_agent/agents/research-agent.md

프롬프트:
"[주제]에 대한 프레젠테이션 리서치를 수행하라.
청중: [청중], 목적: [목적], 슬라이드 수: [수]
research-agent.md의 지침을 따라 구조화된 리서치 보고서를 작성하라."
```

리서치 에이전트 완료를 기다린 후 결과물을 수령한다.

---

## Step 3 — Content Sub-agent 실행

`agents/content-agent.md` 지침에 따라 콘텐츠 에이전트를 spawn한다.

```
에이전트 역할: 콘텐츠 구조화 에이전트
허용 도구: Read, Write
참조 파일: ppt_team_agent/agents/content-agent.md

프롬프트:
"아래 리서치 결과를 바탕으로 프레젠테이션 콘텐츠를 구조화하라.
[Step 2 리서치 결과 전달]
content-agent.md의 지침을 따라 슬라이드별 콘텐츠 명세를 작성하라."
```

콘텐츠 에이전트 완료를 기다린 후 슬라이드 명세를 수령한다.

---

## Step 4 — 출력 형식에 따라 스킬 호출

### A) 웹 프레젠테이션 선택 시
`skills/design-skill.md` 지침을 로드하여 Reveal.js 프레젠테이션을 제작한다.

### B) 파워포인트(.pptx) 선택 시
`skills/pptx-skill.md` 지침을 로드하여 .pptx 파일을 제작한다.

---

## Wrap-up

최종 메시지에 다음을 포함한다:

```
✅ PPT 제작 팀 완료 보고

📋 주제: [주제]
👥 청중: [청중]
🎯 목적: [목적]
📊 슬라이드: [N]장

에이전트 실행 결과:
  ✅/‼️ Research Agent — [조사한 소스 수]개 출처
  ✅/‼️ Content Agent  — [슬라이드 수]장 구조화 완료

최종 결과물:
  📄 파일: [경로]
  🌐 미리보기: [URL 또는 open 명령어]
```
