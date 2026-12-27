# 학습 계획과 기록

매주 강의를 보고 과제를 푼 다음, 결과를 [대표 프로젝트](../agent-permission-lab/)에 반영합니다.

## 주차별 강의와 과제

| 주차 | 강의 | 과제 | 남길 결과물 |
| --- | --- | --- | --- |
| [1](week-01/) | CMU Correctness and Risk ([영상](https://www.youtube.com/watch?v=iXPlvfq8V2U), [슬라이드](https://docs.google.com/presentation/d/14oKkVVqAUEdyyqxpxmkiKkm9Du8ycvjb_fkY-1LIi0E/edit?usp=sharing)) | [I2: Risks and Mitigations](https://github.com/mlip-cmu/s2026/blob/main/assignments/I2_risk.md) | 위험 분석, 점검표 초안 |
| 2 | MIT AI agent security ([영상](https://www.youtube.com/watch?v=w0oGeKxD5Fc), [노트](https://github.com/anishathalye/ai-agent-security-lecture)) | [강의 데모 10, 11번](https://github.com/anishathalye/ai-agent-security-lecture), [Microsoft 간접 인젝션 실습](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) | 실습 보고서 |
| 3 | CMU ML Security ([영상](https://www.youtube.com/watch?v=ItWvj0ReC7Y), [슬라이드](https://docs.google.com/presentation/d/156zIMCVgntdMPxbMLfG_5u35C8LnN6Y1kfh6WbUEAho/edit?usp=sharing)) | [Lab 7: MCP 에이전트와 보안](https://github.com/mlip-cmu/s2026/blob/main/labs/lab07.md) | 에이전트, 가상 도구 3개 |
| 4 | CMU System Security ([영상](https://www.youtube.com/watch?v=0uEfkQse-U0), [슬라이드](https://docs.google.com/presentation/d/15X3grDZ8RrynWgqVxmE-CNwyN-okBs0sTMvAlbKm04c/edit?usp=sharing)) | [I3: Agent Security](https://github.com/mlip-cmu/s2026/blob/main/assignments/I3_agent_security.md) 중 보안 속성 분석 | 위협 모델, 위반 사례 6개 |
| 5 | CMU Behavioral Model Testing ([영상](https://www.youtube.com/watch?v=uJ052mn5a-0), [슬라이드](https://docs.google.com/presentation/d/1MWYG9BLNPfcM-0RW-EuuuMqXfAlo2ViAwIEsk9PB4Mw/edit?usp=sharing)) | [Lab 4: Model Testing](https://github.com/mlip-cmu/s2026/blob/main/labs/lab04.md) | 공격 12개, 정상 업무 8개, 첫 측정값 |
| 6 | CMU Safety ([영상](https://www.youtube.com/watch?v=-Ke2rjadoVM), [슬라이드](https://docs.google.com/presentation/d/1QHa-dtnxL26uOITySUhBYXpE4b8njqRLgwkLAO4xkZM/edit?usp=sharing)) | [I3](https://github.com/mlip-cmu/s2026/blob/main/assignments/I3_agent_security.md) 중 방어와 보장 구현 | 외부 정책 적용 버전 |
| 7 | Berkeley Predictable Noise in LLM ([영상](https://www.youtube.com/watch?v=HV8pugcFVO0), [슬라이드](https://rdi.berkeley.edu/agentic-ai/slides/PredEval.pdf)) | 같은 실험을 반복하고 오차 계산하기 | 방어 방식 비교 결과 |
| 8 | Berkeley Agentic AI Safety & Security ([영상](https://youtube.com/live/CvZDJxd4LKM)) | 막지 못한 공격과 한계 설명하기 | 보고서, 시연 영상 |

## 과제를 푸는 방법

- CMU Lab 7과 I3의 시작 코드는 수강생에게만 제공됩니다. 과제 설명을 참고해 가상의 회사 환경을 직접 만듭니다. 구조가 필요하면 I3의 바탕이 된 [tau2-bench](https://github.com/sierra-research/tau2-bench)를 참고합니다.
- CMU 강의는 [수강생이 과제 정답을 GitHub 포트폴리오로 공개하는 것을 금지](https://github.com/mlip-cmu/s2026#course-syllabus-and-policies)합니다. 이 저장소에도 과제 정답은 올리지 않고, 직접 만든 시나리오와 구현만 올립니다.

## 보조 자료

- [CMU 강의 교재](https://mlip-cmu.github.io/book/): 7장 Planning for Mistakes, 28장 Security and Privacy
- [Stanford CS193T](https://web.stanford.edu/class/archive/cs/cs193t/cs193t.1272/): AI 기초가 필요할 때 1강, 에이전트 구조가 필요할 때 5강
- [MIT 6.566 강의 노트](https://css.csail.mit.edu/6.5660/2026/): 권한 분리와 격리를 더 깊게 공부할 때

강의 전체 목록: [CMU Machine Learning in Production 2026](https://mlip-cmu.github.io/s2026), [Berkeley CS294-196 2025](https://rdi.berkeley.edu/agentic-ai/f25)

## 기록 방법

새 주차를 시작할 때 [TEMPLATE.md](TEMPLATE.md)를 `week-NN/README.md`로 복사합니다.
