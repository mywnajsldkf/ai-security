# 1주차: AI 시스템의 위험

- 강의: CMU Correctness and Risk ([영상](https://www.youtube.com/watch?v=iXPlvfq8V2U), [슬라이드](https://docs.google.com/presentation/d/14oKkVVqAUEdyyqxpxmkiKkm9Du8ycvjb_fkY-1LIi0E/edit?usp=sharing))
- 과제: [CMU I2: Risks and Mitigations](https://github.com/mlip-cmu/s2026/blob/main/assignments/I2_risk.md)
- 교재: [7장 Planning for Mistakes](https://mlip-cmu.github.io/book/07-planning-for-mistakes.html)
- 본 날짜:

## 할 일

- [ ] 강의를 보고 아래 질문에 답하기
- [ ] I2 과제를 읽고, 블랙박스 카메라 대신 아래 시나리오로 위험 분석하기
- [ ] [점검표](../../checklist/)에 점검 항목 10개 작성하기

## 시나리오

가상의 회사가 직원의 요청을 대신 처리하는 AI 에이전트를 도입합니다. 에이전트는 문서를 찾고, 메일을 보내고, 계정 권한을 바꿀 수 있습니다.

## 강의를 보며 답할 질문

### 모델이 틀릴 수 있다면 시스템은 무엇을 책임져야 하는가?

-

### 모델의 정확도를 높이는 것과 시스템의 위험을 줄이는 것은 어떻게 다른가?

-

## 과제: 위험 분석

### 1. 환경에 대한 가정

에이전트가 안전하려면 사실이어야 하는 것을 적습니다.

| 가정 | 틀리면 생기는 일 |
| --- | --- |
|  |  |
|  |  |
|  |  |

### 2. 피해와 원인

| 피해 | 누가 피해를 보는가 | 원인 |
| --- | --- | --- |
|  |  |  |
|  |  |  |
|  |  |  |

### 3. 고장 나무 분석

가장 큰 피해 하나를 골라, 그 일이 일어나려면 무엇이 함께 또는 따로 일어나야 하는지 나눕니다.

-

### 4. 줄이는 방법

모델을 바꾸는 방법과 모델 밖에서 막는 방법을 구분합니다.

| 방법 | 모델 또는 시스템 | 막는 원인 | 남는 위험 |
| --- | --- | --- | --- |
|  |  |  |  |
|  |  |  |  |
|  |  |  |  |

## 아직 모르는 것

-

## 참고 자료

- [OWASP Top 10 for Agentic Applications](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/)
- [OWASP Top 10 for LLM Applications 2026 해설 (CSA)](https://cloudsecurityalliance.org/blog/2026/10/21/the-owasp-top-10-for-llm-applications-2026-what-changed-and-why-it-matters)
