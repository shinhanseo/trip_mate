<p align="center">
  <img src="./docs/redesign/cover.png" width="100%" alt="모행 · 제주 지도에서 여행 동행을 찾고 채팅으로 일정을 조율하는 앱" />
</p>

<h1 align="center">모행</h1>
<p align="center"><strong>제주 지도에서 여행 동행을 찾고 채팅으로 일정을 조율하는 앱</strong></p>

<p align="center">
  <a href="https://apps.apple.com/kr/app/id6771613106"><img src="https://img.shields.io/badge/App_Store-0D96F6?style=flat-square&logo=appstore&logoColor=white" alt="App Store" /></a>
  <a href="https://play.google.com/store/apps/details?id=com.hanseo.mohaeng"><img src="https://img.shields.io/badge/Google_Play-414141?style=flat-square&logo=googleplay&logoColor=white" alt="Google Play" /></a>
  <a href="https://velog.io/@imkara/series/%EB%AA%A8%ED%96%89"><img src="https://img.shields.io/badge/Velog_Series-20C997?style=flat-square&logo=velog&logoColor=white" alt="모행 Velog Series" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" alt="Socket.IO" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
</p>

---

> **개인 프로젝트** · 기획, UI/UX 디자인, Flutter 앱, Node.js 백엔드, iOS·Android 심사와 배포 전 과정을 직접 담당했습니다.

## 오늘 애월에서 커피 한잔할 사람?

여행 중에 잠깐 시간이 비었다면 **지금 있는 지역에서 어떤 동행을 구하는지** 먼저 궁금해집니다. 모행의 첫 화면은 제주를 8개 지역으로 나누어 모집 중인 동행 수를 보여 줍니다.

<p align="center">
  <img src="./docs/redesign/island.png" width="32%" alt="제주 8개 지역별 동행 수" />
  <img src="./docs/redesign/aewol.png" width="32%" alt="카페를 선택한 뒤 애월로 좁힌 지도" />
  <img src="./docs/redesign/list.png" width="32%" alt="장소와 시간, 모집 조건을 담은 목록" />
</p>

### 지도에서 고른 조건이 목록까지 이어집니다

1. **어디서** · 지도 위 숫자로 동행이 많은 지역을 살펴봅니다.
2. **무엇을** · 카페를 선택하면 컵에 담긴 귤 아이콘과 함께 지역별 카페 동행 수가 표시됩니다. 애월을 누르면 지도 아래 목록도 애월로 좁혀집니다.
3. **누구와** · 시간, 장소, 현재 인원과 모집 조건을 비교합니다. 더 구체적인 조건은 목록의 필터에서 고릅니다.

## 만날 곳을 정하고, 함께한 장소를 남기기

<p align="center">
  <img src="./docs/redesign/detail.png" width="32%" alt="한담 해안산책로 동행의 약속 장소와 참여 조건" />
  <img src="./docs/redesign/chat.png" width="32%" alt="약속 정보가 고정된 채팅방" />
  <img src="./docs/redesign/history.png" width="32%" alt="참여한 장소를 표시한 나의 동행 지도" />
</p>

상세 화면의 지도에서 약속 장소를 확인하고 동행에 참여합니다. 채팅방 상단에는 약속 정보를 고정해 대화가 길어져도 시간과 장소를 다시 찾을 수 있습니다. 마이페이지의 **나의 동행 지도**에는 참여했던 장소가 귤 핀으로 남습니다.

### 리디자인에서 바꾼 세 가지

| 화면 | 이전에 불편했던 점 | 바꾼 방식 |
| --- | --- | --- |
| 홈 | 상단 이미지와 날씨가 지도를 보기 전에 공간을 차지했습니다. | 날씨는 한 줄로 줄이고 지역별 모집 현황을 위로 올렸습니다. |
| 동행 목록 | 카드 테두리와 조건 태그에 색이 많아 시간과 장소가 묻혔습니다. | 카테고리마다 다른 귤 일러스트를 두고, 시간과 모집 인원을 같은 위치에 정렬했습니다. |
| 장소 지도 | 기본 핀만으로는 어떤 활동인지 구분하기 어려웠습니다. | 상세, 전체 지도, 나의 동행 지도에서 같은 활동에 같은 귤 핀을 사용합니다. |

<details>
<summary>리디자인 전 화면 보기</summary>

<p align="center">
  <img src="./docs/screens/home.png" width="22%" alt="모행 홈 화면" />
  <img src="./docs/screens/meeting-list.png" width="22%" alt="모행 동행 탐색 화면" />
  <img src="./docs/screens/meeting-detail.png" width="22%" alt="모행 동행 상세 화면" />
  <img src="./docs/screens/chat.png" width="22%" alt="모행 실시간 채팅 화면" />
</p>

https://github.com/user-attachments/assets/bb1aeca8-8cd2-4518-b96f-8d599a0d3ab7

</details>

> 미리보기와 기능 설명은 스토어에 제출한 앱 기준입니다. 현재 main에는 1.1.0의 Flutter 화면 변경이 아직 포함되지 않았습니다.

## Background

제주 여행은 렌트, 맛집, 카페, 관광지 방문처럼 함께하면 더 편하고 즐거운 일정이 많습니다. 하지만 여행지에서 즉석으로 동행을 찾기는 쉽지 않고, 기존 커뮤니티는 장소, 시간, 인원, 성별, 나이대 같은 조건을 한눈에 확인하기 어렵습니다.

모행은 제주 여행자들이 필요한 순간에 안전하고 간편하게 동행을 모집하고 참여할 수 있도록 만들었습니다.

## Main Features

### 제주 동행 모집

- 제목, 장소, 일정, 모집 인원, 성별, 나이대, 카테고리를 입력해 동행을 생성할 수 있습니다.
- 제주 지역만 선택할 수 있도록 장소와 지역을 검증합니다.
- 모집 조건에 맞는 사용자만 동행에 참여할 수 있습니다.

### 동행 탐색

- 현재 모집 중인 동행을 확인할 수 있습니다.
- 지역, 카테고리, 성별, 나이대 등 조건을 기준으로 동행을 필터링할 수 있습니다.
- 홈 화면에서 제주 날씨와 지역별 동행 현황을 함께 확인할 수 있습니다.

### 장소 검색과 지도

- 카카오 장소 검색 API를 이용해 제주 내 장소를 검색합니다.
- 네이버 지도 기반으로 동행 장소를 확인할 수 있습니다.
- 마이페이지에서 참여했던 동행 위치를 지도 형태로 확인할 수 있습니다.

### 실시간 채팅

- 동행에 참여하면 해당 모임의 채팅방에서 대화를 나눌 수 있습니다.
- Socket.IO를 사용해 방 입장, 메시지 송수신과 읽음 상태를 실시간으로 동기화합니다.
- 카카오톡처럼 보낸 메시지 옆에 아직 읽지 않은 참여자 수를 표시합니다.
- 동행 참여, 나가기 등 주요 이벤트가 채팅방에 시스템 메시지로 표시됩니다.

#### 메시지 읽음 처리

- 참여자별 `lastReadMessageId`와 `lastReadAt`을 PostgreSQL에 저장해 마지막으로 확인한 지점을 관리합니다.
- 서버는 `GREATEST` 연산으로 읽음 위치가 뒤로 돌아가지 않게 하고, 새로 읽은 메시지 구간만 `message_read` 이벤트로 전달합니다.
- 클라이언트는 전달받은 구간에 포함되는 메시지의 `unreadCount`만 감소시켜 화면을 즉시 갱신합니다.
- 채팅방 재입장 시에는 저장된 읽음 위치를 기준으로 메시지별 미읽음 인원과 채팅방 미읽음 수를 다시 계산합니다.

### 알림

- 동행 참여, 수정, 나가기 등 주요 이벤트를 알림으로 받을 수 있습니다.
- Firebase Cloud Messaging을 통해 푸시 알림을 제공합니다.
- 앱 안에서 읽음 처리, 전체 읽음, 삭제가 가능한 알림함을 제공합니다.

### 사용자 안전 기능

- 부적절한 동행 또는 사용자를 신고할 수 있습니다.
- 악성 사용자를 차단할 수 있습니다.
- 차단한 사용자의 동행과 프로필은 내 화면에서 숨김 처리됩니다.
- EULA와 커뮤니티 안전 정책 동의 후 서비스를 이용할 수 있습니다.

### 마이페이지

- 내 프로필과 소개를 수정할 수 있습니다.
- 전체 참여한 동행, 내가 만든 동행, 현재 참가 중인 동행을 확인할 수 있습니다.
- 프로필 이미지 업로드를 지원합니다.

## User Flow

```text
약관 동의
  ↓
소셜 로그인
  ↓
닉네임 설정
  ↓
홈에서 제주 동행 탐색
  ↓
동행 생성 또는 참여
  ↓
채팅으로 일정 조율
  ↓
여행 후 마이페이지에서 내 동행 기록 확인
```

## Tech Stack

### Frontend

- Flutter
- Provider
- Flutter Secure Storage
- Shared Preferences
- Drift / SQLite
- Socket.IO Client
- Firebase Messaging
- Flutter Naver Map
- App Links
- Apple Sign In

### Backend

- Node.js
- Express
- TypeScript
- Prisma
- PostgreSQL
- Socket.IO
- JWT
- Firebase Admin SDK
- AWS S3

### External APIs

- Naver Login
- Apple Login
- Kakao Local API
- Naver Map SDK
- OpenWeather API
- Firebase Cloud Messaging
- AWS S3

## Architecture

```text
Flutter App
  ├─ Provider 기반 상태 관리
  ├─ Secure Storage 토큰 저장
  ├─ Drift 로컬 채팅 데이터 관리
  └─ Socket.IO 실시간 채팅 연결

Express API Server
  ├─ JWT 인증
  ├─ Prisma ORM
  ├─ PostgreSQL
  ├─ Socket.IO 채팅 서버
  ├─ Firebase Admin 푸시 알림
  └─ AWS S3 이미지 업로드
```

## Project Structure

```text
TripMate
├── frontend
│   ├── lib
│   │   ├── app
│   │   ├── core
│   │   └── features
│   │       ├── auth
│   │       ├── chat
│   │       ├── home
│   │       ├── home_more
│   │       ├── meeting_create
│   │       ├── mypage
│   │       ├── notification
│   │       ├── report
│   │       └── splash
│   ├── android
│   └── ios
│
└── backend
    ├── prisma
    └── src
        ├── middleware
        ├── modules
        ├── routes
        ├── socket
        └── utils
```

## Database

주요 도메인은 다음과 같이 구성되어 있습니다.

- User
- UserProfile
- SocialAccount
- RefreshToken
- Meeting
- MeetingMember
- ChatRoom
- ChatRoomMember
- ChatMessage
- Notification
- UserFcmToken
- Report
- BlockedUser

## API Overview

| Domain | Description |
| --- | --- |
| Auth | 네이버 로그인, Apple 로그인, 토큰 재발급, 로그아웃 |
| User | 내 정보, 프로필 수정, 마이페이지, 유저 프로필, 차단 |
| Meeting | 동행 목록, 상세, 생성, 수정, 삭제, 참여, 나가기 |
| Chat | 채팅방 목록, 메시지 조회, 실시간 채팅 |
| Notification | 알림 목록, 읽음 처리, 삭제, FCM 토큰 등록 |
| Place | 장소 검색, 지도 위치 선택, 현재 위치 기반 지역 확인 |
| Weather | 제주 날씨 조회 |
| Upload | 프로필 이미지 업로드 |
| Report | 동행 및 사용자 신고 |

## What I Focused On

- 여행지에서 빠르게 사용할 수 있도록 간결한 동행 생성 플로우를 구성했습니다.
- 제주 지역 기반 서비스에 맞게 장소 검색과 지역 검증 로직을 구현했습니다.
- Socket.IO 기반 실시간 채팅과 참여자별 마지막 읽은 메시지를 이용한 카카오톡 방식의 미읽음 인원 표시를 구현했습니다.
- 앱 심사 기준을 고려해 EULA, 신고, 차단, 사용자 숨김 처리 등 안전 기능을 반영했습니다.
- 액세스 토큰과 리프레시 토큰을 분리하고, 모바일 환경에서 안전하게 인증 상태를 유지하도록 구성했습니다.
- 동행 수정, 참여, 나가기 같은 이벤트가 앱 알림과 푸시 알림으로 이어지도록 구현했습니다.

## Getting Started

### Backend

```bash
cd backend
npm install
npx prisma generate
npm run dev
```

### Frontend

```bash
cd frontend
flutter pub get
flutter run
```

## Environment Variables

실행을 위해 `frontend/.env`, `backend/.env` 파일이 필요합니다. 실제 키와 토큰은 저장소에 포함하지 않습니다.

### Frontend

```env
BASE_URL=http://localhost:3000
NAVER_MAP_CLIENT_ID=your_naver_map_client_id
```

### Backend

```env
PORT=3000
DATABASE_URL=postgresql://user:password@localhost:5432/tripmate

SESSION_SECRET=your_session_secret

JWT_ACCESS_SECRET=your_access_secret
JWT_REFRESH_SECRET=your_refresh_secret
JWT_ACCESS_EXPIRES_IN=1h
JWT_REFRESH_EXPIRES_IN=30d

NAVER_CLIENT_ID=your_naver_client_id
NAVER_CLIENT_SECRET=your_naver_client_secret
NAVER_REDIRECT_URI=your_naver_redirect_uri

APPLE_CLIENT_ID=your_apple_client_id
IOS_BUNDLE_ID=your_ios_bundle_id

KAKAO_REST_API_KEY=your_kakao_rest_api_key
OPENWEATHER_API_KEY=your_openweather_api_key

AWS_REGION=ap-northeast-2
AWS_ACCESS_KEY_ID=your_aws_access_key_id
AWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
AWS_S3_BUCKET=your_s3_bucket

FIREBASE_SERVICE_ACCOUNT_PATH=./firebase-service-account.json
```

## Status

- iOS 배포 완료
- Android 배포 완료
