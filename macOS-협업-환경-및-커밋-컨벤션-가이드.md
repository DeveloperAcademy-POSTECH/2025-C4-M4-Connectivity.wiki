> 모든 예시는 macOS (Apple Silicon/Intel 공통) 기준입니다.

## 1. 필수 도구 확인

| 도구      | 최소 버전                        | 설치 확인            | 없을 때 조치                                 |
| --------- | ------------------------------- | ------------------- | -------------------------------------------- |
| Git       | 2.40+                           | `git --version`     | `brew install git`                           |
| Xcode     | 15 이상 (Command Line Tools 포함) | `xcode-select -p`   | App Store 또는 `xcode-select --install`      |
| Homebrew  | 4.0+                            | `brew -v`           | [brew.sh](https://brew.sh) 공식 설치 스크립트 |
| Lefthook  | 자동 설치됨                      | ―                   | `brew install lefthook`                      |

> **TIP:** Apple Silicon 칩이면 `arch -arm64 brew …` 또는 전환된 Homebrew(`/opt/homebrew`) 사용 여부만 확인하세요.

## 2. 저장소 클론

```sh
git clone https://github.com/DeveloperAcademy-POSTECH/2025-C4-M4-Connectivity.git
cd 2025-C4-M4-Connectivity
```

## 3. 최초 1회 자동 세팅

```sh
make setup
```

**Makefile 타깃이 수행하는 작업**

1. `scripts/*.sh` 실행 권한 부여
2. Lefthook 설치 (`brew list lefthook` 후 필요 시 설치)
3. Git 훅(dir `.git/hooks/`)에 Lefthook 스크립트 심볼릭 링크 생성
4. 커밋 템플릿(`.gitmessage.txt`)을 전역이 아닌 로컬 설정

```sh
git config commit.template .gitmessage.txt
```

설정 완료 메시지 `✅ 설정 완료! 이제 커밋 시 자동으로 검사됩니다.` 가 출력되면 성공입니다.

## 4. 브랜치 생성 규칙

```sh
git checkout -b feature/<키워드>     # 예) feature/login
git checkout -b bugfix/<키워드>      # 예) bugfix/keyboard-crash
```

`check-branch.sh` 훅이 다음 두 조건을 검사합니다.

- 허용 prefix : `feature` | `bugfix` | `hotfix` | `refactor` | `release` | `test` | `ci` | `docs`
- 형식 : `prefix/소문자·숫자·.-_`

규칙을 어기면 커밋 전에 오류가 발생하므로 이름을 수정하세요.

## 5. 커밋 메시지 작성 규칙 (업데이트 반영)

### ✅ 제목 형식

커밋 메시지의 제목은 다음 형식을 따라야 합니다:

`(Gitmoji␠)Type.␠요약 설명`

- **Gitmoji:** 선택 사항 (✨, 🐛, ♻️ 등)
- **Type.:** 대문자로 시작하는 타입 (Feat., Fix., Refactor., …)
- **요약 설명:** 30자 이내 권장 (한 줄로 작성)

#### 예시

```text
♻️ Refactor. DateFormatter 인스턴스 개선
✨ Feat. 로그인 API 연동
Fix. 타이머 버그 수정
```

❌ 잘못된 예시:

- fix. 로그인 구현 → Type 소문자
- Refactor: 구조 개선 → 구분자 오류
- ♻️Refactor.구조 개선 → 공백 없음

> 요약이 30자 초과인 경우에는 경고만 표시되며 커밋은 가능함

### ℹ️ 본문 섹션 (선택)

본문에 다음 섹션이 존재하면 경고 없이 통과하며, 누락되어도 커밋은 진행 가능합니다.

**Why:**

- 왜 이 변경이 필요한가요?

**How:**

- 어떤 방식으로 수정했나요?

**Tag:**

- #refactor #api #ci 등 검색용 태그

해당 섹션이 누락되면 “ℹ️ 선택 섹션 누락 경고” 메시지가 표시됩니다.

## ✅ 자동 검사 흐름 요약

| 항목                | 검사 여부         | 실패 시 동작           |
| ------------------- | ---------------- | ---------------------- |
| 제목 형식           | 필수             | ❌ 커밋 중단           |
| 요약 길이           | 권장 (30자 이내) | ⚠️ 경고만 출력         |
| 본문 Why / How / Tag| 권장             | ⚠️ 경고만 출력         |
| Merge / README.md   | 예외 처리        | ✅ 검사 생략           |

## 6. 문제 해결 가이드 (FAQ)

| 증상                              | 원인/해결                                                                 |
| --------------------------------- | ------------------------------------------------------------------------ |
| make: lefthook: command not found | Homebrew PATH 미적용. 터미널 재실행 또는 `eval "$(/opt/homebrew/bin/brew shellenv)"` |
| zsh: command not found: brew      | Homebrew 미설치                                                          |
| 커밋 시 ❌ 제목 형식 오류           | Gitmoji·Type·요약 형식인지, Type이 대문자 시작인지 확인                  |
| 커밋 시 ⚠️ 본문 섹션 누락 경고      | Why, How, Tag 중 하나 이상 누락됨 (권장사항)                             |
| 브랜치명 ❌ 형식 오류               | 예외 브랜치인지(main/develop 등) 또는 prefix 규칙 확인                   |

## 7. 첫 커밋 체크리스트

1. `git pull --rebase origin develop` 으로 최신 기반 확보
2. 새 브랜치 생성 `git checkout -b feature/<키워드>`
3. 코드 작성 후 `git add`
4. `git commit` — 포맷·규칙 자동 검사
5. `git push --set-upstream origin feature/<키워드>`
6. Pull Request 생성 (GitHub) → CI 성공 여부 확인

## 8. 참고 자료

- [Gitmoji 공식](https://gitmoji.dev)
- SwiftFormat 옵션: `swiftformat --help`
- [Lefthook 문서](https://github.com/evilmartians/lefthook)