# contacts-cli

macOS **연락처(Contacts / AddressBook)** CLI. 이름·소속·번호·이메일로 사람을 찾고, 전화/이메일 핸들을
이름으로 역조회한다(읽기 전용). 추가·수정·병합은 Contacts.app 을 거쳐 쓴다. Python 3 stdlib-only, 의존성 0.

`messages-cli`(`msg`)와 짝을 이루는 별도 도구다. `msg`가 메시지 표시용으로 연락처 *이름*만
해석하는 데 비해, `contacts`는 **전체 카드**(여러 번호·이메일·라벨·소속·직함·생일)를 노출한다.

## 설치
```sh
ln -sf "$PWD/contacts" ~/.local/bin/contacts   # PATH에 ~/.local/bin 가정
# 단일 SKILL.md(SSOT)를 Claude·Codex 양쪽에 심링크:
ln -sf "$PWD/.claude/skills/contacts" ~/.claude/skills/contacts
ln -sf "$PWD/.claude/skills/contacts" ~/.codex/skills/contacts
```

## 사용
```sh
contacts <query>                    # = search. 이름·소속·번호·이메일 부분일치
contacts search <query> [--json]
contacts show <query> [--json]      # 단일 인물 전체 카드(여러 매칭이면 후보 제시)
contacts lookup <handle> [--json]   # 전화/이메일 → 이름 역조회
contacts list [--limit N] [--json]  # 전체 간략 목록
contacts dupes [--limit N] [--json] # 같은 번호·메일을 가진 카드(Contacts.app 에 보이는 것만)

# 연락처 추가 (Contacts.app 경유, 미리보기+확인. Automation 권한 필요)
contacts add "홍길동" --phone 010-1234-5678 --email a@b.com --org "회사" [--title 팀장]
contacts add --first John --last Smith --phone ... [--dry-run] [--force]
# 라벨은 `라벨:값` (값마다 따로). 전화 기본 mobile, 이메일 기본은 --org 있으면 work 아니면 home
contacts add --last 홍 --first 길동 --org 도청 --phone work:064-710-0000 --phone 010-1234-5678 --email home:a@b.com

# 수정 (대상이 정확히 1장일 때만. 여러 장이면 후보와 id 를 보여 주고 멈춘다)
contacts update 홍길동 --org 제주도청 --title 주무관 --add-phone work:064-710-0000 \
                --remove-phone 010-1111-2222 --set-email-label work:a@b.com [--dry-run] [--force]
contacts update <id>:ABPerson --first 길동            # 동명이인·중복 카드는 id 로

# 병합: 남길 카드에 번호·메일(합집합)과 빈 이름·소속을 옮긴 뒤 다른 카드를 지운다
contacts merge <남길 대상> <지울 대상> [--prefer-drop] [--first …] [--dry-run] [--force]
```
- 모든 쓰기는 **바뀌기 전·후 미리보기 → y/N 확인**(비대화형은 `--force` 필수), `--dry-run` 지원.
- 쓰기 직전 대상 카드의 **vCard 를 `~/.local/state/contacts/backup/`**(`$XDG_STATE_HOME` 우선, 저장소 밖, 600)에 백업한다.
  update 는 수정 전 카드, merge 는 두 카드 모두. 백업에 실패하면 아무것도 쓰지 않는다.
- merge 는 남길 카드에 옮긴 결과를 **다시 읽어 확인한 뒤에만** 다른 카드를 지운다. 주소·메모·생일·사진은 옮기지 않는다(백업 vCard 에 남음).
- 연락처 **단독 삭제 명령은 두지 않는다.**

## 설계 노트
- 데이터: `~/Library/Application Support/AddressBook/**/AddressBook-v22.abcddb`.
  실제 연락처는 대부분 `Sources/<UUID>/` 하위 DB들에 있다(메인 DB는 비어있을 수 있음).
  `**` glob으로 모두 읽어 합친다.
- **읽기는 read-only·비파괴**: 각 DB를 `file:…?mode=ro` URI로 직접 연다(-wal 사이드카까지 보여
  방금 add 한 연락처가 즉시 조회됨). 열기 실패 시 `immutable=1`로 폴백. 복사도 쓰기도 없다.
  **Full Disk Access 불필요**(메시지 chat.db와 다른 점).
- **이름 조합**: CJK는 성+이름(`compose_name`), 서양식은 First Middle Last.
- **전화 매칭**: 국가코드 무관하게 끝 8자리. 이메일은 소문자.
- **멀티소스 병합**: 같은 이름끼리 묶은 뒤, 핸들(전화8/이메일)을 하나라도 공유하면
  union-find로 한 사람으로 병합. 핸들이 안 겹치는 동명이인은 따로 둔다(과병합 방지).
- **add(쓰기)는 abcddb를 직접 안 건드린다**: Core Data+CardDAV로 동기화되는 DB라 직접 쓰면
  손상·덮어쓰기 위험. 대신 **Contacts.app을 osascript로 구동**(공식 경로). 이름/번호/이메일은
  AppleScript 문자열 보간이 아니라 **argv로 전달**해 인젝션을 원천 차단(messages-cli send와 동일).
  기본 = 미리보기 + 중복검색 + 확인, `--force`로 스킵, 비대화형은 `--force` 필수. **Automation 권한** 필요.
- **라벨은 `라벨:값`**: `--phone-label` 같은 별도 옵션 대신 값 앞에 붙인다. 번호가 여럿일 때
  (사무실 유선 + 휴대폰) 값마다 라벨이 다르기 때문이다. 접두어가 표준 라벨 목록
  (전화 mobile/iphone/main/home/work/other/homefax/workfax/pager, 이메일 home/work/school/icloud/other,
  한글 별칭 휴대폰·직장·회사·집·기타)에 있을 때만 라벨로 본다. 목록에 없는 접두어는 오타로 보고
  멈춘다(`wrok:010…` 이 그대로 번호로 저장되는 것 방지).

- **update/merge 대상 특정**: DB 로 후보 카드를 찾고, 그 카드의 레코드 id 중 Contacts.app 에 실제로 있는 것
  (꺼진 계정·읽기 전용 소스 제외)을 osascript 로 확인한다. "전" 상태도 Contacts.app 에서 다시 읽는다.
  레코드 id(`…:ABPerson`)는 `show`·`--json`(`ids`)에 나온다. iCloud 동기화 뒤 id 가 바뀔 수 있으니 쓰기 직전에 다시 조회한다.
- **Contacts.app 이 느릴 때**: 동기화 중엔 한 건에 수 분 걸리기도 한다. osascript 300초 + AppleEvent `with timeout`.

## 범위 밖
연락처 단독 삭제(의도적으로 없음), 주소·메모·생일 편집, vCard 내보내기, 탭 자동완성, 계정 지정, 커스텀 라벨.
연락처를 **대량**으로 iCloud에 넣는 쪽은 `ji-google-workspace-admin/contacts/`(조직 명부 CardDAV) 참조.
