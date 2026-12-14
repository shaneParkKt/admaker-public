# Admaker

[![방문](https://hits.sh/github.com/shaneParkKt/admaker-public.svg?view=today-total&label=%EB%B0%A9%EB%AC%B8)](https://hits.sh/github.com/shaneParkKt/admaker-public/)
[![다운로드](https://img.shields.io/github/downloads/shaneParkKt/admaker-public/total?label=%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C)](https://github.com/shaneParkKt/admaker-public/releases)

**광고 영상을 기획부터 생성·편집·내보내기까지 한 곳에서 만드는 AI 광고 영상 에디터**의 데스크톱 앱 배포 저장소입니다.

[![Admaker 소개 영상](docs/admaker-demo.webp)](docs/admaker-demo.mp4)

<sub>미리보기를 누르면 소리가 있는 1080p 영상(mp4)을 볼 수 있습니다.</sub>

이 저장소에는 설치 파일과 릴리스 노트만 올라옵니다. 소스 코드는 공개하지 않습니다.

## 소개

Admaker 는 상품·매장 정보만 넣으면 광고 기획안, 장면 구성, 이미지·영상·음악·내레이션까지 AI 로 만들어 바로 편집할 수 있게 해 주는 광고 영상 제작 도구입니다.

| 모드 | 하는 일 |
|------|---------|
| **Quick** | 사진 몇 장과 매장 정보로 짧은 광고 영상을 빠르게 완성 |
| **Planner** | 광고 기획안과 스토리보드를 만들고 장면별로 다듬은 뒤 영상으로 생성 |
| **Studio** | 타임라인 편집기. 텍스트·스티커·전환 효과·모자이크·자막, AI 이미지·영상·BGM·보이스 생성 |

데스크톱 앱은 웹 버전과 같은 기능에 더해 다음을 제공합니다.

- 큰 영상도 내 PC 에서 바로 인코딩해 저장하는 로컬 내보내기
- 작업 폴더의 사진·영상·자막 파일을 바로 불러오기
- AI 에이전트(Agent) 연결로 대화하며 광고 만들기

## 다운로드

[최신 릴리스](https://github.com/shaneParkKt/admaker-public/releases/latest)에서 운영체제에 맞는 파일을 받으세요.

| OS | 파일 | 설치 |
|----|------|------|
| Windows | `Admaker-<버전>-win-setup.exe` | 설치 마법사를 따라 설치합니다. 바탕화면·시작 메뉴 바로가기가 만들어집니다. |
| macOS | `Admaker-<버전>-mac.pkg` | Apple Silicon·Intel 겸용입니다. 처음 열 때 막히면 **시스템 설정 → 개인정보 보호 및 보안 → 그래도 열기**를 누르세요. 설치가 끝나면 앱이 바로 실행됩니다. |

## 릴리스 노트

새 버전이 나올 때마다 아래에 변경 사항이 자동으로 추가됩니다 (최근 10개). 전체 기록은 [Releases](https://github.com/shaneParkKt/admaker-public/releases)에서 볼 수 있습니다.

<!-- releases:start -->
### 1.14.6 (2026-12-14)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.6)

#### 버그 수정
- 3D 모델 방법 선택 카드 필수 + Sculta 패키지 동봉
- Blender도 3D 방법 카드에서 고른 뒤에만 + 카드 선택 유지
- 해외 접속 차단 화면에서 소개 페이지·법적 문서 열기 (구글 OAuth 검수)

### 1.14.5 (2026-12-11)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.5)

#### 새 기능
- Sculta(무료) 3D 모델 만들기 — 고른 뒤 설치, 판단 기준
- 비슷한 도구를 action 하나로 합치고 화면 보조 도구는 app 묶음으로 — ad 묶음 100 → 76개

### 1.14.4 (2026-12-10)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.4)

#### 버그 수정
- MCP 바로 올리기는 SNS 업로드 창으로 + 바뀐 프로젝트는 새로 만들어 올리기

### 1.14.3 (2026-12-10)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.3)

#### 기타
- 안정성 개선 및 버그 수정

### 1.14.2 (2026-11-30)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.2)

#### 기타
- 안정성 개선 및 버그 수정

### 1.14.1 (2026-11-30)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.1)

#### 기타
- 안정성 개선 및 버그 수정

### 1.14.0 (2026-11-29)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.0)

#### 새 기능
- 같이 편집 중인 공유 링크 헤더에 안전한 메뉴 노출

#### 버그 수정
- 머지에서 빠진 프로 편집 MCP 도구 11종 다시 넣기

### 1.13.7 (2026-11-29)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.13.7)

#### 버그 수정
- 링크 재발급·권한 변경 시 이전 링크 끄기, 받은 공유 프로젝트 대시보드 삭제
- 주인이 링크를 재발급해도 자기 프로젝트에서 쫓겨나지 않게

### 1.13.6 (2026-11-28)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.13.6)

#### 새 기능
- 미리보기 프록시 하드웨어 디코딩, 재생 위치 우선 순서, 앱 큰 파일 브라우저 변환 막기
- 앱 미리보기 프록시 키프레임 1초(원본 fps 기준), 비트레이트 3.5Mbps
- 앱에서 타임라인 썸네일을 앱 ffmpeg으로 뽑고 디스크에 캐시
- 앱 화면 JS 힙 상한을 PC 메모리에 맞춤 (4GB 이하 2GB, 8GB 이하 3GB)

### 1.13.5 (2026-11-28)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.13.5)

#### 새 기능
- SNS 업로드용 영상은 다운로드 없이 만들어 바로 올리기
- 로그인 전 서비스 소개 페이지와 /login 분리
- 헤더 로그인 옆에 데스크톱 앱 받기 버튼 추가
- 리캡 장면 조각을 키프레임 복사로 빠르게 자르고 대용량 기준을 100MB로
- 소개 책에 Agent·MCP, 공유, 유튜브 업로드·성과 관리 쪽 보강
- 앱 화면 멈춤 기록·복구, 원본 정보 캐시, 오디오 파형을 앱 ffmpeg으로

#### 버그 수정
- MCP(Agent) 작업 중에도 패널·팝업·미리보기 열고 닫기 허용 — 생성·편집만 막기
- 소개 페이지 형태를 화면 크기 대신 주소로 결정
- 파일·공유 메뉴의 '광고' 표기를 '프로젝트'로 변경
- 다른 PC·탭의 최신 저장본을 옛 화면으로 덮어쓰지 않게 저장 충돌 처리
<!-- releases:end -->

## 라이선스

Copyright (c) 2026 KT Corporation. All rights reserved.

배포되는 앱은 KT 의 독점 소프트웨어입니다. KT 의 사전 서면 허가 없이 복제, 수정, 배포, 외부 공개할 수 없으며, 리버스 엔지니어링·디컴파일과 이를 통한 재구현을 금지합니다. 전문은 [LICENSE](./LICENSE)를 참고하세요.
