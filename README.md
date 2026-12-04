# 전지연 졸업전시 초대장 (깃허브 페이지)

| 파일 | 하는 일 |
|---|---|
| index.html | 초대장 (`?c=코드` 로 이름이 들어감) |
| link.html | 이름 → 초대 링크 만들기 |
| visits.html | 등록된 방문 일정 모아 보기 (비밀번호) |
| config.js | Apps Script 주소 넣는 곳 |
| invite.ics | 일정 없을 때 캘린더 파일 |
| apps-script.gs | 구글 시트에 붙여 넣을 코드 (깃허브에 안 올려도 됨) |

## 1. 일정 받을 구글 시트 만들기 (5분)
1. 구글 시트 새로 만들기 → 메뉴 **확장 프로그램 > Apps Script**
2. 기본 코드를 지우고 `apps-script.gs` 내용을 통째로 붙여 넣기
3. 맨 위 `const KEY = '여기에-비밀번호';` 를 나만 아는 말로 바꾸고 저장
4. 오른쪽 위 **배포 > 새 배포** → 유형 **웹 앱** → 실행 계정 **나**, 액세스 **모든 사용자** → 배포 (구글 권한 허용 창이 뜨면 허용)
5. 나오는 웹 앱 URL(`https://script.google.com/macros/s/…/exec`)을 복사해서 `config.js` 의 따옴표 안에 붙여 넣기

코드를 고친 뒤에는 **배포 > 배포 관리 > 수정(연필) > 버전: 새 버전** 으로 다시 배포해야 반영돼요. (주소는 그대로)

## 2. 깃허브에 올리기
1. 깃허브에서 새 저장소 만들기 (예: `invite`)
2. **Add file > Upload files** 로 `index.html`, `link.html`, `visits.html`, `config.js`, `invite.ics` 올리기
3. 저장소 **Settings > Pages** → Source **Deploy from a branch**, Branch **main / (root)** → Save
4. 1~2분 뒤 `https://아이디.github.io/invite/` 로 열림

## 3. 쓰기
- 링크 만들기: `https://아이디.github.io/invite/link.html` → 이름 한 줄에 하나씩 → 복사
- 일정 보기: `https://아이디.github.io/invite/visits.html` → 1번에서 정한 비밀번호
- 링크 모양: `https://아이디.github.io/invite/?c=6rmA6rWQ7IiY` (= 김교수)
