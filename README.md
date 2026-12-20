# study-log

알고리즘 · 데이터 분석 · 보안 실습 기록. 푼 문제 코드보다 **무엇을 어떻게 분석했는지**를 남기는 것이 목적입니다.

## 구조

| 폴더 | 내용 | 기록 방식 |
|---|---|---|
| `백준/` | 백준 풀이 | BaekjoonHub 확장 프로그램이 자동 커밋 |
| `kaggle/` | 캐글 노트북·대회 | 노트북 + 분석 요약 (`kaggle/_template.md`) |
| `portswigger/` | Web Security Academy 랩 | writeup (`writeups/_template.md`) |
| `dreamhack/` | Dreamhack 워게임 | writeup |
| `webhacking-kr/` | Webhacking.kr | writeup |
| `htb/` | Hack The Box | **종료된 머신만** writeup |
| `tryhackme/` | TryHackMe 룸 | writeup |
| `defense/` | 방어(블루팀) 실습: CyberDefenders, LetsDefend 등 | 분석 보고서 (`defense/_template.md`) |

## 작성 규칙

1. 폴더 안에 `주제/랩이름.md` 형태로 한 건당 파일 하나, 커밋 하나.
2. 취약점 원리 → 재현 과정 → 방어 방법, 3개 항목은 짧게라도 적는다.
3. 플래그, 정답, 진행 중인 대회·활성 머신 풀이는 올리지 않는다. 각 사이트 약관을 먼저 확인한다.
4. 자격증명, 토큰, 개인정보, 실제 대상 IP는 올리지 않는다. 스크린샷도 확인 후 올린다.

## 캐글 자동 수집 (GitHub Actions)

`.github/workflows/kaggle-sync.yml`이 매주 내 캐글 노트북을 `kaggle/<노트북이름>/`으로 가져와 커밋한다.

1. 캐글 Settings → API에서 토큰을 만든다.
2. 이 레포 Settings → Secrets and variables → Actions에 `KAGGLE_USERNAME`, `KAGGLE_KEY`를 등록한다.
3. Actions 탭에서 `kaggle-sync`를 수동 실행(Run workflow)해 확인한다.

Secrets가 없으면 워크플로는 아무것도 하지 않고 종료한다. 노트북 출력에 개인정보가 없는지 확인 후 공개한다.

## 백준 자동 커밋 설정 (BaekjoonHub)

1. 크롬에 BaekjoonHub 확장 프로그램을 설치한다.
2. 확장에서 GitHub 로그인 후 이 레포를 연동 대상으로 선택한다.
3. 백준에서 "맞았습니다!"를 받으면 `백준/` 아래에 코드와 문제 README가 커밋된다.

연동 시 폴더 구조는 도구가 정합니다. 이 레포의 다른 폴더와 겹치면 별도 레포로 분리하세요.
