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
### 1.15.6 (2026-12-24)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.15.6)

#### 새 기능
- 타임라인 Row 배경을 재생 범위 안/밖으로 다르게 칠하기
- 재생 화질 아이콘 + 보기 메뉴·오른쪽 패널에 추가
- 보기 메뉴 재생 화질을 펼침 메뉴로
- 인물 AI 만들기에 캐릭터 시트 추가
- 저장됨 표시를 타임라인 위로 옮기고 저장 직후만 또렷하게
- Studio 단축키를 Premiere Pro 키로 + 단축키 창에서 직접 바꾸기
- 저장 상태·재생 화질·미리보기를 캔버스와 타임라인 사이 띠로 이동
- 오른쪽 패널 구분자 핸들을 타임라인 핸들과 같게
- 앱 숨은 렌더 창에서 재생 영상 인코딩 — 미리 만들기 중 편집 버벅임 제거

#### 버그 수정
- MIX 위쪽·눈금자 아래 선, MIX 아이콘 호버·클릭 펼치기, 목표 드롭다운 정렬
- 타임라인 줌·스크롤 후 Row 배경이 중간부터 칠해지던 문제
- MIX 설정 스냅샷 고정 + 미터 진단 함수
- 앱 인코딩 재생 중 MIX 미터가 안 움직이던 문제
- 앱 다운로드 설정 파일형식에 MOV·MXF 표시 + 다운로드 창과 연결
- 앱 인코딩 재생 중 MIX 채널별 미터
- 미디어 프록시 캐시 사이드 이펙트 보완 (호스트별 429·저장 재시도·불완전 응답)
- 앱 재시작 후 MIX 채널 미터 + 전체 노브 자리 최고 피크
- 캐릭터 라인업·표정 시트 프롬프트 보강
- 재생 중 MIX 채널 미터 계산이 계속 버려지던 문제
- 앱 MIX 채널 미터를 파형으로 바로 계산 + MIX 단은 앱에서만
- MIX '깨짐' → '음량 초과' + 설명 툴팁
- 채팅 위 파란 구분선은 호버 때만, 타임라인 호버 라인 두께 통일
- 미리보기 버튼 오른쪽·아래 여백 똑같이
- 앱 첫 재생 장면 전환 끊김 — 편집이 멈추면 재생 영상 미리 인코딩

#### 기타
- 캐릭터 시트 썸네일을 실제 생성 결과로 교체

### 1.15.5 (2026-12-23)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.15.5)

#### 새 기능
- 편집용 프록시 — 키프레임 0.25초, 작아도 무거운 원본 프록시, 백그라운드 ffmpeg 양보, 외장 GPU
- 단축키 방식 고르기 (Admaker 기본 / Premiere Pro / After Effects)
- Premiere·After Effects 단축키 추가 + 단축키 표 하나로 정리
- Quick·Planner 미리보기와 공유 보기 화면에도 재생 위치 단축키
- Studio MIX 단 — 종류별 채널 볼륨·좌우·끄기·솔로·미터
- 재생 화질 메뉴와 프레임 드롭 표시등

### 1.15.4 (2026-12-22)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.15.4)

#### 새 기능
- 조정 탭 프리셋·LUT 한 목록 + LUT 불러오기, 효과 썸네일 자체 렌더로 교체
- 왼쪽 레일 8개 묶음 + 패널 위 AI 탭, 모자이크 패널 단계화
- 왼쪽 패널 안쪽을 목업대로 (만들기 방식 탭·템플릿 칩·찾기 칩·AI로 만들기·효과 칩·오디오 파형)
- 스튜디오 패널 목업 맞춤 (효과 더보기·모자이크 하단 버튼·텍스트·AI 생성창·썸네일 캐시)
- 자막 탭 목업 맞춤, 오디오 재생 버튼 색·생성창 스크롤 정리
- 효과 4묶음·묶음 보기 더보기 제거, 모자이크 고급 정리
- step-lockup·smear-exit 텍스트 효과 + 쇼츠 메신저 창·속마음 글자 층
- 효과음은 생성 전에 기본 라이브러리부터 찾기

#### 버그 수정
- 이미지 패널을 Pixabay 검색으로 로드
- 검색 결과 없음의 AI로 만들기를 낮은 버튼으로
- 상단 메뉴 드롭다운 항목 이름 잘림

### 1.15.3 (2026-12-18)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.15.3)

#### 버그 수정
- 한 번에 뜬 선택 카드 여러 장이 같이 골라지던 문제
- 대시보드 유튜브 영상은 공개된 것만 보여 주기

### 1.15.2 (2026-12-17)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.15.2)

#### 버그 수정
- 유튜브를 Agent·MCP에서 빼고 소개 페이지 Agent·MCP 내용 제거 (구글 유튜브 검수)
- Agent 유튜브 올리기 기능 되돌리기 (소개 페이지 Agent·MCP 제거는 유지)
- SNS 채널 연결 해제 확인 문구에 30일 안 재연결 시 성과 유지 안내
- SNS 업로드 성과·기록을 지금 연결한 채널 기준으로 보여 주기

### 1.15.1 (2026-12-16)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.15.1)

#### 새 기능
- 왼쪽 ADMAKER 메뉴 + 광고 리스트 정렬(이름순·수정순·생성순)
- ADMAKER 메뉴 아이콘을 플레이(세모) 아이콘으로
- 즐겨찾기 버튼 정리 + ADMAKER 영상 정렬·검색
- 파일 메뉴 이전 버전으로 되돌리기

#### 버그 수정
- SNS 업로드 화면 문서 전체 스크롤 수정
- 프로젝트 불러오는 중 MCP 편집 명령이 빈 새 프로젝트를 만들어 이동하지 않게
- 긴 한글 파일명 저장 실패 (ENAMETOOLONG) 수정
- 긴 이름 이미지 작업 폴더 저장 실패 + 대시보드 admaker-local:// 영상 오류

### 1.15.0 (2026-12-15)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.15.0)

#### 새 기능
- 'ADMAKER로 만들어진 영상' 공개/비공개 표기

#### 기타
- 대시보드 왼쪽 사이드바 항상 접힘 상태로 고정

### 1.14.8 (2026-12-15)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.8)

#### 새 기능
- 'ADMAKER로 만들어진 영상' 섹션 + 바로 재생 창

#### 버그 수정
- 도구 설명 따옴표 때문에 앱이 켜지지 않던 문제
- 'ADMAKER로 만들어진 영상' 제목 아이콘을 favicon 로고로
- 불러오지 못한 미디어의 '불러오는 중' 표시가 끝나지 않던 문제
- 확인 팝업이 휑해 보이지 않게 레이아웃·설명 보강

### 1.14.7 (2026-12-14)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.7)

#### 버그 수정
- 성과 상세에서 같은 플랫폼에 여러 번 올린 영상 구분
- 유튜브 분석 시간 초과 — 백그라운드 작업으로 이어 받기

### 1.14.6 (2026-12-14)

[다운로드](https://github.com/shaneParkKt/admaker-public/releases/tag/admaker-app-v1.14.6)

#### 버그 수정
- 3D 모델 방법 선택 카드 필수 + Sculta 패키지 동봉
- Blender도 3D 방법 카드에서 고른 뒤에만 + 카드 선택 유지
- 해외 접속 차단 화면에서 소개 페이지·법적 문서 열기 (구글 OAuth 검수)
<!-- releases:end -->

## 라이선스

Copyright (c) 2026 KT Corporation. All rights reserved.

배포되는 앱은 KT 의 독점 소프트웨어입니다. KT 의 사전 서면 허가 없이 복제, 수정, 배포, 외부 공개할 수 없으며, 리버스 엔지니어링·디컴파일과 이를 통한 재구현을 금지합니다. 전문은 [LICENSE](./LICENSE)를 참고하세요.
