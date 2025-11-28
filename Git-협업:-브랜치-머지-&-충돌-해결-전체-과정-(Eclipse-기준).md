📌 Git 협업: 브랜치 머지 & 충돌 해결 전체 과정 (Eclipse 기준)

3명이 협업할 때 각자 브랜치 → main → 다음 브랜치 순서로 머지하는 완전한 절차 정리.

1. 각자 브랜치에서 작업

A → devA

B → devB

C → devC

모두 로컬에서 작업 → commit → push.

2. A가 가장 먼저 main으로 PR 생성 & 머지

GitHub에서:

base: main
compare: devA


PR → Review → Merge.

📌 A가 Merge 되면

👉 main 브랜치가 최신 상태가 됨

3. B는 main 변경 사항을 자신의 브랜치(devB)로 가져와야 함
📍 Step 1) 이클립스에서 main 브랜치로 변경
프로젝트 우클릭 → Team → Switch To → main

📍 Step 2) main 최신 내용 가져오기
Team → Pull


(또는 Fetch From Upstream → Merge origin/main)

→ GitHub main과 Eclipse main이 동일해짐.

4. 다시 devB 브랜치로 돌아가기
Team → Switch To → devB

5. main → devB 로 머지

Git Repositories 창에서:

origin/main → 오른쪽 클릭 → Merge


이 시점에서
⚠ 충돌(Conflict)이 발생할 수 있음

6. 충돌 파일 해결하기
🔥 충돌 표시 형식

파일을 열면 이런 표시가 보임:

<<<<<<< HEAD
(내 브랜치 devB 코드)
=======
(main 코드)
>>>>>>> origin/main

해결 방법

main 버전 쓸 것인지, 내 코드를 쓸 것인지 선택

또는 두 코드 섞어서 작성

충돌 마커 3종은 반드시 삭제:

<<<<<<< HEAD
=======
>>>>>>> origin/main


마지막에 소스 문법 오류({, ;, import 등) 확인

파일 저장

❗ 이 과정은 충돌 난 모든 파일에서 동일하게 수행해야 함.

7. 충돌 해결 후 Staging

파일 저장 후:

Git Staging 창 → Unstaged → Staged 로 이동 (Add to Index)


모든 충돌 파일이 Staged Changes로 옮겨지면 OK.

8. Merge Commit 생성하기

충돌 파일들을 모두 Staged 상태로 만든 후:

👉 Commit 버튼 또는 Commit and Push 클릭

커밋 메시지 예:

Resolve merge conflict with origin/main


→ 이 커밋이 있어야 이클립스가 “충돌 해결됨” 상태로 인식함

9. push (필수)

충돌 해결 후 commit 하였다면:

Team → Push to Upstream


→ 최신 devB 코드가 GitHub에 업로드됨.

10. B가 이제 main으로 PR 보내기

GitHub에서:

base: main
compare: devB


PR → 리뷰 → Merge.

11. 같은 방식으로 C도 반복

A → B → C 순서로 진행하면 충돌 최소화.

📌 최종 정리 흐름도 (전체 요약)
1) A 작업 → devA → PR → main merge
2) B: main Checkout → Pull → devB로 돌아감 → main Merge → 충돌 해결 → Commit → Push → PR
3) C도 동일

📌 이 절차가 필요한 이유

main이 항상 최신 상태를 유지

다음 개발자는 반드시 main을 업데이트하고 브랜치에 반영

충돌이 순차적으로 해결되어 큰 문제를 방지

팀원 모두 코드 기준이 동일해짐

📌 Eclipse에서 자주 발생하는 오류 & 해결
① 충돌 다 해결했는데 프로젝트 이름에 [Conflicts devB] 남아 있음

→ Commit이 아직 안 된 상태
→ Team → Commit 하면 사라짐.

② 충돌 해결했는데도 빨간 X가 사라지지 않음

→ 에러가 아닌 Warning일 수 있음
→ Problems 탭에서 Errors가 0이면 문제 없음
→ Project → Clean 또는 Refresh(F5) 실행.

③ origin/main 내용이 안 받아와지면

→ Fetch 설정에서 Branch 고정 문제
→ Remote 설정 삭제 후 다시 연결하면 해결.