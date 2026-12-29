# 안녕하세요, 전태윤입니다

**데이터를 정리하고, 그 결과를 남이 이해할 수 있게 설명하는 개발자**를 목표로 공부하고 있습니다.
백석대학교 첨단IT학부 3학년에 재학 중이고, 공공데이터 분석과 웹 보안 진단 도구를 팀 프로젝트로 만들었습니다.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 기술 스택

| 구분 | 기술 | 써 본 곳 |
|---|---|---|
| 언어 | Python, JavaScript | 데이터 분석 노트북, 크롬 확장프로그램 |
| 데이터 분석 | pandas, NumPy, matplotlib, Jupyter | KODC 표층 수온 65,073행 정제·추세 분석 |
| 웹·백엔드 | Flask, HTML/CSS, Chrome Extension(Manifest V3) | 로컬 진단 서버와 확장프로그램 연동 |
| 네트워크·보안 | Wireshark / TShark, Npcap | HTTP·HTTPS 패킷 분석 실습, PCAP 자동 분석 |
| 협업 | Git, GitHub(Fork·PR·Merge), Notion | 팀 저장소 PR #1 작성·머지, 팀 문서 정리 |

## 주요 프로젝트

### 수온·수질·조식동물과 갯녹음 상관관계 분석 — `rocky-reef-barren`
> 국립수산과학원 KODC 정선해양관측 표층 수온 1962~2025년 **65,073행**을 pandas로 정제해, 한반도 해역이 얼마나 따뜻해졌는지 계산한 팀 프로젝트입니다. (2026.11 – 2026.12, 4인 팀)

- **A파트(수온) 담당.** 표층(0 m)만 남기고 2026년 미완료 관측과 결측을 제외해 65,073행·정점 309곳을 분석 대상으로 정리했습니다.
- 해마다 관측한 정점과 달이 달라 단순 연평균에는 그 차이가 섞입니다. **정점·월 평년값을 뺀 편차**로 바꿔 계산해, 남해 추세가 0.05 → **0.18 ℃/10년**으로 제대로 드러났습니다.
- 해역별·계절별 **10년당 상승률과 95% 신뢰구간**(5년 블록 부트스트랩)을 내고, 그림 2종(`A1_sst_trend.png`, `A2_season_trend.png`), 요약표(`summary_A.csv`, 754행), 보고서 3절을 작성했습니다.
- 팀 저장소에 **PR #1을 올려 머지**했습니다(커밋 `a50ce55`, `cf8f295`).

### WebShield X — 크롬 확장 기반 웹 보안 진단 도구
> 크롬 확장프로그램과 Flask 로컬 서버로 사이트의 보안 설정(보안 헤더·쿠키 속성)을 진단하고, 인증 취약점 실험 결과를 정량 평가하는 팀 프로젝트입니다. (2026.11)

- **시연 영상·발표 자료 담당.** 9단계 시연 흐름을 설계하고, 62장면 대본·AI 나레이션·자막·편집까지 맡아 **8분 26초** 최종 영상을 완성했습니다.
- 보고서와 계획서의 실제 화면·수치를 대조해 대본에 반영했습니다. (브라우저 진단 **31/31 일치**, F1 **1.0**, AuthLab 취약·방어 각 **150/150**, 실험 실행 300회)
- 통제된 로컬 환경의 결과라는 한계와 미확보 증거(LIVE PCAP 0건, 수동 GUI 검증 대기)를 영상과 문서에 그대로 표기했습니다.

## 지금 하는 일

- 겨울방학 기간에 맞춰 프로젝트 문서와 포트폴리오를 정리하고 있습니다.
- 관심 분야: 데이터 분석, 웹·네트워크 보안, 백엔드 개발

## 연락

- GitHub: [@bu20224272](https://github.com/bu20224272)
- Email: wjsxo0628@naver.com
- 포트폴리오 PDF: [Taeyun_Jeon_Portfolio.pdf](./Taeyun_Jeon_Portfolio.pdf) (공개용 · 전화번호 제외)

<!-- 저장소는 팀 프로젝트라 비공개입니다. 코드 열람이 필요하면 메일로 알려 주세요. -->
