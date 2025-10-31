### 1️⃣ 작업 시작 전 – 최신 코드 가져오기
```
git checkout main
git pull --rebase origin main
```
- 목적: 내 로컬 main이 원격(main)과 완전히 동일한 상태로 맞추기
- git pull 대신 git pull --rebase를 써야 merge 커밋이 쌓이지 않고, 히스토리가 깔끔하게 유지됨.

### 2️⃣ 코드 수정 및 커밋
```
# 작업 후
git add .
git commit -m "✨ Feature: 로그인 버튼 UI 수정"
```
- 커밋은 작은 단위로, 명확한 메시지로!

### 3️⃣ 푸시 전 — 충돌 방지를 위한 최신화
```
git pull --rebase origin main
```
- 내 로컬 커밋을 원격 최신 커밋 위로 다시 쌓는(rebase) 과정.

### 4️⃣ 원격에 반영 (push)
```
git push origin feature/1-button-ui
```


