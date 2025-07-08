# 협업 환경 설정 가이드

모든 예시는 macOS (Apple Silicon/Intel 공통) 기준입니다.


## 1. 필수 도구 확인

| 도구         | 최소 버전                | 설치 확인                | 없을 때 조치                                 |
| ------------ | ----------------------- | ----------------------- | -------------------------------------------- |
| Git          | 2.40+                   | `git --version`         | `brew install git`                           |
| Xcode        | 15 이상 (Command Line Tools 포함) | `xcode-select -p`        | App Store 또는 `xcode-select --install`      |
| Homebrew     | 4.0+                    | `brew -v`               | [https://brew.sh](https://brew.sh) 공식 설치 스크립트 |
| Lefthook     | 자동 설치됨              | ―                       | `brew install lefthook`                      |

> **TIP**: Apple Silicon 칩이면 `arch -arm64 brew …` 또는 전환된 Homebrew(`/opt/homebrew`) 사용 여부만 확인하세요.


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

## 5. 커밋 메시지 작성 흐름

1. `git add <변경 파일>`
2. `git commit` → 자동으로 `.gitmessage.txt` 템플릿이 열림
3. 예시

   ```
   ♻️ Refactor. 네비게이션 로직 개선

   Why:
   - 다중 Scene 전환 시 중복 코드가 발생해 유지보수 난이도가 높았음

   How:
   - Router 패턴 도입
   - Scene enum → CaseIterable로 통합

   Tag: #refactor #router #swift
   ```

4. 저장 & 종료 → commit-msg 훅이 다음을 확인
   - Gitmoji ␠ Type. ␠ 요약 패턴 만족
   - Why/How 섹션 존재
   - 요약 30자 초과 시 경고(커밋은 진행)

## 6. 자동 코드 포맷

- pre-commit 훅 실행 순서
  1. `check-branch.sh` (브랜치명 검사)
  2. `swiftformat .` (지정 규칙으로 전체 파일 재포맷)

`swiftformat` 후 포맷된 변경 사항이 있으면 커밋이 중단됩니다.

**해결 방법**: `git add -u` 로 재추가 후 다시 `git commit`.

## 7. 문제 해결 가이드 (FAQ)

| 증상                              | 원인/해결                                                                 |
| --------------------------------- | ------------------------------------------------------------------------ |
| `make: lefthook: command not found` | Homebrew PATH 미적용. 터미널 재실행 또는 `eval "$(/opt/homebrew/bin/brew shellenv)"` |
| `zsh: command not found: brew`      | Homebrew 미설치                                                          |
| 커밋 시 ❌ 제목 형식 오류           | Gitmoji·Type·요약 형식인지, Type이 대문자 시작인지 확인                  |
| 커밋 시 ❌ 본문 누락                | Why: 와 How: 항목이 모두 있어야 함                                       |
| 브랜치명 ❌ 형식 오류               | 예외 브랜치인지(main/develop 등) 또는 prefix 규칙 확인                   |

## 8. 첫 커밋 체크리스트

1. `git pull --rebase origin develop` 으로 최신 기반 확보
2. 새 브랜치 생성 `git checkout -b feature/<키워드>`
3. 코드 작성 후 `git add`
4. `git commit` — 포맷·규칙 자동 검사
5. `git push --set-upstream origin feature/<키워드>`
6. Pull Request 생성 (GitHub) → CI 성공 여부 확인

## 10. 참고 자료

- [Gitmoji 공식](https://gitmoji.dev)
- SwiftFormat 옵션: `swiftformat --help`
- [Lefthook 문서](https://github.com/evilmartians/lefthook)