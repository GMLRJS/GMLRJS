### 안희건 · 백엔드 개발자

공공 연구기관의 경영정보·구매·자산 시스템을 3년 넘게 만들어 온 백엔드 개발자입니다.
Java·Spring 백엔드와 Angular 화면, 데이터 설계부터 서버 배포까지 다룹니다.

**이력서** → https://gmlrjs.github.io

**Stack**
Java · Spring · TypeScript · Angular · Oracle · PostgreSQL · Docker Compose · Linux

**대표 개인 프로젝트 · [뚝딱로그](https://indigo-comte-2bb.notion.site/42c8b946e3988180b452fe44a054f683)**
사진과 짧은 메모를 카톡으로 보내면 네이버 블로그 원고를 써서 임시저장까지 해 주는 서비스. 개인 도구에서 시작해 외부 사용자 대상으로 운영해 본 경험
(Python · Playwright · Claude API · Cloudflare Workers · Ubuntu)

- **부하 테스트로 찾은 병목**: 20명 동시 요청에서 189건 중 111건 연결 끊김 → 접속 대기 줄·동시 작업 수·파일 잠금 조정 후 300건 오류 0
- **서버가 꺼져도 메시지 유실 없음**: Cloudflare Worker가 4초 안에 응답이 없으면 메시지와 사진을 7일 보관하고, 서버가 살아나면 순서대로 처리
- **계정 제재 위험 분리**: 원고는 서버, 네이버 임시저장은 사장님 PC에서 처리해 계정 정보가 PC 밖으로 나가지 않게 설계
- **원가 61% 절감**: 모델 4가지 조합을 실측 비교해 편당 약 1,300원 → 330~680원
- **조용한 실패 없애기**: 첫 사용자 장애에서 PC 프로그램이 말없이 꺼지는 문제를 발견, 상태 표시와 자동 재개로 해결

운영 중인 서비스라 코드는 비공개입니다. 기술 결정과 문제 해결 과정은 링크에 정리했습니다.

**개인 프로젝트** · AI(Claude)와 함께 기획부터 배포까지 혼자 만든 것들
- [gajing](https://github.com/GMLRJS/gajing) · 가징: 맛집 릴스를 인스타 DM으로 보내면 지도에 꽂아 주고 친구 지도와 합쳐 주는 서비스 (Node.js, SQLite, Claude API, 네이버·카카오 지도) · [기술 정리](https://indigo-comte-2bb.notion.site/42c8b946e398817d933dcfc3c4f8ce3a)
- [gaemijip-app](https://github.com/GMLRJS/gaemijip-app) · 개미집: 주식 손익을 치킨·국밥으로 바꿔 보여 주는 개미 커뮤니티 (Capacitor, 공공데이터 시세 API, GitHub Actions) · [기술 정리](https://indigo-comte-2bb.notion.site/42c8b946e39881c69232ea895d258eb8)
- [geugeo-mango](https://github.com/GMLRJS/geugeo-mango) · 그거망고: 그 시절 폰 색감 카메라. 실제 사진 수백 장을 분석해 만든 필터 (Swift, Core Image, Python) · [기술 정리](https://indigo-comte-2bb.notion.site/42c8b946e3988172b462cd1b5a71c98c)
- [nuneul-gamja](https://github.com/GMLRJS/nuneul-gamja) · 눈을감자: 공중화장실 변기 안쪽을 미리 가려 주는 앱 (Swift, Core ML) · [기술 정리](https://indigo-comte-2bb.notion.site/42c8b946e39881afb6e2fd02745bf9b6)
- [kyeojamaja-todo](https://github.com/GMLRJS/kyeojamaja-todo) · 켜자마자: 앱을 켜는 순간 할 일을 알려 주는 투두 (Swift, App Intents)

각 저장소 README에 만들면서 겪은 문제와 해결 과정을 적어 두었습니다.

**공개 저장소**
- [finalProj](https://github.com/GMLRJS/finalProj) · 그룹웨어와 AI를 결합한 공동주택 통합관리 시스템 (교육 과정 최종 프로젝트, 팀장·DB 설계)
- [golf](https://github.com/GMLRJS/golf) · MediaPipe로 골프 스윙 자세를 분석하는 Flask 서버
- [face_ai](https://github.com/GMLRJS/face_ai) · MediaPipe 얼굴 랜드마크 기반 얼굴인식 모듈

회사 프로젝트 코드는 공개하지 않습니다.
