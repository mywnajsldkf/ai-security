# 학습 계획과 기록

공개 강의를 먼저 보고, 배운 내용을 [대표 프로젝트](../agent-permission-lab/)에 적용합니다.

## 주차별 강의

| 주차 | 중심 강의 | 함께 볼 자료 | 적용할 내용 |
| --- | --- | --- | --- |
| [1](week-01/) | MIT 1강 Introduction, threat models ([노트](https://css.csail.mit.edu/6.5660/2026/lec/l01-intro.txt), [영상](https://mit.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=eeda3900-e754-4df8-8369-b3df013fdde3)) | [CS193T 1강](https://web.stanford.edu/class/archive/cs/cs193t/cs193t.1272/lectures/01-welcome/), [OWASP 에이전트 Top 10](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) | 점검표 초안 |
| 2 | MIT 17강 AI agent security ([영상](https://www.youtube.com/watch?v=w0oGeKxD5Fc), [노트와 데모](https://github.com/anishathalye/ai-agent-security-lecture)) | [CS193T 3강](https://web.stanford.edu/class/archive/cs/cs193t/cs193t.1272/lectures/03-context/), [Microsoft 레드티밍 실습](https://github.com/microsoft/AI-Red-Teaming-Playground-Labs) | 프롬프트 인젝션 재현과 분석 |
| 3 | MIT 5강 Privilege separation ([노트](https://css.csail.mit.edu/6.5660/2026/lec/l06-openssh.txt), [영상](https://mit.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=dc27ef9e-ca4f-4758-8749-b3df013fdef5)) | [CS193T 5강](https://web.stanford.edu/class/archive/cs/cs193t/cs193t.1272/lectures/05-agents/), [MCP 보안 권고](https://modelcontextprotocol.io/docs/latest/tutorials/security/security_best_practices) | 에이전트 권한 위협 모델 |
| 4 | MIT 2강 OS and VM isolation ([노트](https://css.csail.mit.edu/6.5660/2026/lec/l02-isolation.txt), [영상](https://mit.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=83f9728a-9528-4acf-8f4d-b3df013fde3a)) | | 격리된 환경에서 에이전트와 도구 실행 |
| 5 | Berkeley Agent Evaluation ([영상](https://www.youtube.com/watch?v=VfOA2a0dj4w)) | [CS193T 6강](https://web.stanford.edu/class/archive/cs/cs193t/cs193t.1272/lectures/06-control-ai/), [AgentDojo](https://github.com/ethz-spylab/agentdojo) | 공격과 정상 업무 평가 |
| 6 | MIT 6강 Data center infrastructure ([노트](https://css.csail.mit.edu/6.5660/2026/lec/l07-google.txt), [영상](https://mit.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=1d2ca028-4cdd-4db3-93c2-b3df013fdf1f)) | [CaMeL 논문](https://arxiv.org/abs/2503.18813) | 도구 호출별 권한 검사와 감사 로그 |
| 7 | Berkeley Predictable Noise in LLM ([영상](https://www.youtube.com/watch?v=HV8pugcFVO0), [슬라이드](https://rdi.berkeley.edu/agentic-ai/slides/PredEval.pdf)) | | 반복 실험과 오차 표시 |
| 8 | Berkeley Agentic AI Safety & Security ([영상](https://youtube.com/live/CvZDJxd4LKM)) | | 남은 위험 정리와 보고서 |

MIT 1, 2, 5, 6강 영상은 로그인이 필요할 수 있습니다. 영상이 열리지 않으면 공개된 강의 노트로 공부합니다.

강의 전체 목록: [MIT 6.566 2026](https://css.csail.mit.edu/6.5660/2026/), [Berkeley CS294-196 2025](https://rdi.berkeley.edu/agentic-ai/f25), [Stanford CS193T](https://web.stanford.edu/class/archive/cs/cs193t/cs193t.1272/)

## 기록 방법

새 주차를 시작할 때 [TEMPLATE.md](TEMPLATE.md)를 `week-NN/README.md`로 복사합니다.
