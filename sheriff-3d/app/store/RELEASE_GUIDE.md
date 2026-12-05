# 🚀 Google Play 출시 도우미

「황야의 배지」를 Google Play에 올리기까지 한 장으로 정리했어요. 위에서부터 차례로 체크하세요.

---

## 1. 준비물 체크리스트

| ✅ | 할 일 | 어디서 |
|---|---|---|
| ☐ | Google Play 개발자 계정 만들기 ($25, 신원 확인) | play.google.com/console |
| ✅ | 업로드 키(.jks) 만들고 **따로 백업** (비밀번호도) | 만들어 둠: `sheriff-upload.jks` + `KEY_INFO.txt` (저장소에는 없음 · 직접 보관) |
| ✅ | 출시용 AAB 만들기 (버전 1.8.2 · versionCode 11) | 만들어 둠: `badge-of-the-frontier-1.8.2.aab` (테스트용 APK도 있음) |
| ✅ | 개인정보처리방침 **연락처 이메일 채우기** | `starbadge.studio@gmail.com` |
| ✅ | 개인정보처리방침을 인터넷 주소로 공개 (GitHub Pages 등) | `https://guem0110.github.io/day2-game1-webapp/sheriff-3d/privacy.html` (Settings → Pages 켜기) |
| ☐ | (온라인 순위표를 쓴다면) Firebase 프로젝트 + `firestore.rules` 게시 | `app/README.md` 1단계 |
| ☐ | 스토어 등록정보: 앱 이름·짧은/자세한 설명 | `store/listing.md` |
| ☐ | 아이콘 512×512, 그래픽 이미지 1024×500, 스크린샷 8장 | `store/` 폴더 |
| ☐ | 앱 콘텐츠 설문 (광고 없음·콘텐츠 등급·데이터 보안·타겟층) | `store/listing.md` 아래 표 |

### 업로드 키 지문 (Play Console에서 확인할 때 비교용 · 비밀 아님)
- SHA-1: `94:AC:02:0C:38:1B:AC:76:73:47:39:86:D1:E1:69:9C:EC:27:5F:8D`
- SHA-256: `B5:47:40:B9:F9:81:FD:FA:D2:F0:AB:49:D4:84:14:69:86:D0:74:D6:2E:29:61:21:0E:0A:2E:14:11:7B:D9:EB`
- 처음 올릴 때 「Play 앱 서명」을 켜 두면(기본값) Google이 실제 배포 키를 보관하고, 이 키는 **올리기용**으로만 써요. 잃어버려도 Play Console에서 재설정을 요청할 수 있지만 시간이 걸리니 꼭 백업하세요.

---

## 2. 비공개 테스트 진행표 (새 개인 계정은 필수)

> 현재 기준: **테스터 12명 이상이 14일 연속 참여**해야 프로덕션 출시를 신청할 수 있어요. 조건은 바뀔 수 있으니 Play Console 대시보드 안내를 꼭 확인하세요.
> 여유 있게 **15~20명**을 모으면 중간에 빠지는 사람이 있어도 안전해요.

| 날짜 | 할 일 | 체크 |
|---|---|---|
| D-3 | 테스터 모집 글 올리기 (아래 3번) · Gmail 주소 받기 | ☐ |
| D-1 | Play Console → 테스트 → 비공개 테스트 트랙 만들기 · AAB 업로드 · 테스터 이메일 목록 등록 | ☐ |
| Day 1 | 검토 통과 후 「테스트 참여 링크」를 테스터들에게 보내기 · 설치 확인 | ☐ |
| Day 2 | 아직 설치 안 한 사람에게 다시 안내 · 12명 이상인지 확인 | ☐ |
| Day 3 | 첫 의견 모으기 (버그·불편한 점) | ☐ |
| Day 5 | 👥 함께하기로 테스터끼리 한 판씩 해 보기 (참여 기록 쌓기) | ☐ |
| Day 7 | 중간 점검: 오류 수정한 새 AAB 올리기 (versionCode +1) | ☐ |
| Day 10 | 테스터 감사 인사 · 주간 이벤트·보스 러시 해 보도록 안내 | ☐ |
| Day 12 | 남은 설치 문제 정리 · 스토어 설명·스크린샷 최종 확인 | ☐ |
| Day 14 | 14일 연속 참여 조건 달성 확인 | ☐ |
| Day 15 | 프로덕션 → 새 버전 만들기 → **프로덕션 액세스 신청** (설문 답하기) | ☐ |

**테스터가 꼭 해야 하는 것**
1. 테스트 참여 링크에서 「테스터 되기」 누르기
2. Play 스토어에서 앱 설치
3. 14일 동안 **앱을 지우지 않기** (가끔 한 판씩 하면 더 좋아요)

---

## 3. 테스터 모집 글 (복사해서 쓰세요)

> 「테스트 참여 링크」는 Play Console → 테스트 → 비공개 테스트 → **테스터** 탭 맨 아래에 있어요. 아래 `[링크]` 자리에 붙여 넣으세요.

### 가족·친구·동료용 (카톡·문자, 짧게)
```
🤠 내가 만든 게임 「황야의 배지」를 구글 플레이에 올리려고 해!
출시하려면 테스터 12명이 14일 동안 설치해 둬야 해서 부탁할게 🙏

1) 구글 플레이에 쓰는 Gmail 주소를 나한테 알려 줘
2) 내가 보내는 링크에서 「테스터 되기」 → 설치
3) 14일 동안 지우지만 말아 줘 (가끔 한 판 해 주면 더 좋아!)

서부 보안관이 돼서 보스 14마리를 물리치는 3D 게임이야. 광고 없고 무료야 😄
```

### 링크 보낼 때 (Gmail 받은 뒤)
```
고마워! 🙌 아래 링크 열고 「테스터 되기」 누른 다음, 이어서 나오는 구글 플레이 링크에서 설치해 줘.
[링크]
설치가 안 되면 구글 플레이에 로그인한 계정이 알려 준 Gmail과 같은지 확인해 줘!
```

### 커뮤니티·카페·SNS용 (한국어)
```
[테스터 모집] 서부 3D 액션 게임 「황야의 배지」 🤠 (안드로이드 · 14일)

혼자 만든 게임을 구글 플레이에 출시하려고 합니다.
비공개 테스트에 참여해 주실 분 15~20명을 찾아요!

🎮 이런 게임이에요
- 악당 웨이브를 막고 거대 보스 14마리와 대결 · 무대 12곳
- 📖 이야기 모드 20장 · 🌙 밤 습격 · 🃏 카드 모험 · 🏇 탈것 경주
- 친구와 최대 4명 협동 · 🐉 이번 주 친구 레이드
- 광고·결제·로그인 없음 · 한국어/영어

🙏 참여 방법
1. 댓글이나 쪽지로 구글 플레이용 Gmail 주소를 알려 주세요
2. 받은 링크에서 「테스터 되기」 → 설치
3. 14일 동안 앱을 지우지 말아 주세요 (가끔 한 판!)

🐞 게임 안 일시정지 화면의 「버그 신고」로 의견을 주시면 큰 도움이 돼요.
서로 테스트 품앗이도 환영합니다! 감사합니다 🤠
```

### Community post (English)
```
[Testers wanted] "Badge of the Frontier" – Wild West 3D action game 🤠 (Android · 14 days)

I made this game on my own and I'm getting it ready for Google Play.
I'm looking for 15–20 people to join the closed test!

🎮 About the game
- Hold off outlaw waves and fight 14 giant bosses across 12 stages
- 📖 20-chapter story · 🌙 Night raid · 🃏 Card adventure · 🏇 Mount races
- Co-op with up to 4 friends · 🐉 weekly friend raid
- No ads, no purchases, no login · English/Korean

🙏 How to join
1. Send me the Gmail address you use on Google Play (comment or DM)
2. Open the link I send, tap "Become a tester", then install
3. Please keep the app installed for 14 days (an occasional game helps!)

🐞 You can send feedback with "Report a bug" on the pause screen.
Happy to test your app in return. Thank you! 🤠
```

---

## 4. 의견 받는 법
- 간단하게: 단체 카톡방 하나 만들어 버그 사진·의견 받기
- Play Console → 테스트 → 비공개 테스트 → 「의견 URL 또는 이메일」 칸에 연락처 넣기
- 받은 의견은 아래 표로 정리하면 다음 버전 계획이 쉬워요

| 날짜 | 누가 | 내용 | 고칠까? | 고친 버전 |
|---|---|---|---|---|
| | | | | |

---

## 5. 프로덕션 신청 직전 체크리스트
| ✅ | 확인 |
|---|---|
| ☐ | 테스터 12명 이상 · 14일 연속 참여 조건 충족 |
| ☐ | 최신 AAB의 versionCode가 이전보다 큼 |
| ☐ | 앱 콘텐츠의 모든 설문이 「완료」 |
| ☐ | 개인정보처리방침 주소가 열리고 연락처가 적혀 있음 |
| ☐ | 스토어 설명에 없는 기능을 약속하지 않음 (광고·결제 없음 표시 맞음) |
| ☐ | 실제 폰에서: 설치 → 튜토리얼 → 한 판 → 저장·이어하기 → 사진 저장 확인 |
| ☐ | 프로덕션 액세스 신청 설문: 테스트에서 받은 의견과 고친 점 적기 |

---

## 6. 출시 후 할 일
- 오류 기록 보기: Firebase 콘솔 → Firestore → `errors` 컬렉션 (게임 버전·기기 종류·오류 내용). claude.ai 버전은 순위표 문서의 `errs` 칸에 남아요
- 🎬 홍보 영상: `store/promo.mp4`를 YouTube에 올리고(일부 공개 가능) 그 주소를 스토어 등록정보의 「동영상」 칸에 넣기
- 📱 세로 영상: `store/promo-vertical.mp4`(1080×1920, 15초)는 YouTube 쇼츠·인스타 릴스·틱톡용
- 🌐 영어 등록정보: `store/listing_en.md`를 Play Console → 기본 스토어 등록정보 → 번역 추가(영어)에 붙여 넣기
- 첫 주: 리뷰에 답글 달기 · 충돌(ANR/크래시) 보고서 확인 (Play Console → 품질)
- 업데이트할 때마다 `app/android/app/build.gradle`의 versionCode +1, versionName 올리기
- 게임 안 「📰 새 소식」 내용(`NEWS`)을 업데이트 내용으로 바꾸기
- 앱은 5판 이상 즐긴 사람에게 한 번만 별점을 부탁해요 (자동)
