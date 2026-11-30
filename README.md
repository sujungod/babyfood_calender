# 이유식 캘린더

GitHub Pages: Settings → Pages → Deploy from a branch → main / (root) → Save.

## 가족 공유 (선택)
Firebase Console에서 프로젝트와 Web app을 생성하고 Authentication의 이메일/비밀번호 로그인 활성화, 가족 공용 사용자 계정 생성, Firestore Database 생성. Firestore 규칙은 아래와 같이 게시하고 GitHub Pages 도메인을 Authentication 승인 도메인에 추가합니다.

```
rules_version = '2';
service cloud.firestore {
 match /databases/{database}/documents {
  match /families/{uid} {
   allow read, write: if request.auth != null && request.auth.uid == uid;
  }
 }
}
```
웹앱 가족 공유에서 웹 앱 구성 JSON 및 공용 계정으로 로그인합니다. 초기 연결 시 기존 공유 일정 또는 현재 기기 일정을 선택합니다. 비밀번호를 저장소에 올리지 마세요. 재접속 시 연결이 필요합니다. 동시 수정 충돌은 마지막 저장 우선입니다. Firebase 미설정 시 기기 저장만 사용합니다.

기준일 아침 재고는 해당 날짜 새벽 입고를 포함합니다. 배송은 다음 날 반영하며 변경 불가 일수는 기본 오늘과 내일입니다. 추천은 30일 추가 배송 계획이며 실제 주문 및 소비기한 검증은 별도입니다.
