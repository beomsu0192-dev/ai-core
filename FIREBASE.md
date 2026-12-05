# 모든 방문자가 함께 쓰도록 Firebase 연결하기

먼저 README.md 순서대로 GitHub Pages에 사이트를 올리세요.

1. https://console.firebase.google.com 에서 프로젝트를 만듭니다. 무료 요금제(Spark)로 시작할 수 있습니다.
2. 프로젝트에 **웹 앱**을 추가하고, 표시되는 `firebaseConfig` 값을 복사합니다.
3. **Authentication → Sign-in method**에서 **Google**을 사용 설정합니다.
4. **Authentication → Settings → 승인된 도메인**에 `아이디.github.io` 를 추가합니다.
5. **Firestore Database**를 만들고(프로덕션 모드), **규칙** 탭에 `firestore.rules` 내용을 붙여 넣고 게시합니다.
6. `config.js`의 `firebase:` 값에 2번 설정을 넣고 GitHub에 올립니다.
7. 사이트에서 Google 로그인 후 화면의 **내 사용자 ID**를 복사합니다.
8. 그 ID를 `config.js`의 `adminUid`와 Firestore 규칙의 `ADMIN_UID`에 넣습니다. 규칙은 다시 **게시**해야 합니다.

## 운영
- 올라온 게임은 "승인 대기" 상태입니다. 관리자로 로그인해 직접 플레이해 본 뒤 **승인하고 공개**를 누르세요.
- 신고는 Firestore의 `reports` 컬렉션에서 확인하고, 게임 화면의 **관리자 삭제**로 지웁니다.
- 부적절한 한줄평은 `players` 컬렉션에서 해당 문서를 수정하거나 지웁니다.

## 알아둘 점
- `firebaseConfig`는 공개되어도 되는 식별값입니다. 보호는 **보안 규칙**이 합니다. 서비스 계정 키는 절대 올리지 마세요.
- 승인 대기 게임은 목록에서만 숨겨집니다. 데이터베이스를 직접 읽을 줄 아는 사람은 볼 수 있습니다.
- 플레이 수는 로그인한 사용자만 기록되며, 조작을 완전히 막지는 못합니다.
- 방문자가 늘면 무료 한도를 넘을 수 있으니 Firebase 콘솔의 사용량을 확인하세요.
- 로그인을 받으므로 개인정보처리방침과 이용약관을 준비하세요.
