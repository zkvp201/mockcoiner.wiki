# GIT 사용법
## 환경설정
```
git config --global user.name 유저명
git config --global user.email 이메일주소
```

## 원격저장소 폴더를 로컬저장소로 복사

```bash
git clone 사용자명@호스트:/원격/저장소/경로
```

## 현재 상태 확인

```bash
git status
```

## 브랜치 확인

```
git branch -a
```

## WORK FLOW

+ master : 최종
+ dev : 웹 - 홍진백
+ new/mathModel : 수학적 모델 - 영환
+ new/mlModel :  학습모델 - 종진

```
- 새 기능 추가 : new ⚡️ [기능명]
- 버그 수정 : fix 🛠 [버그명]
- 코드 수정, 자잘한 코드 구성 변경 : chore 💼 [기능명, 작업명]
- 리팩토링 : refactor ✨ [작업명]
```

## 브랜치 만드는 법

```
git checkout -b "브랜치명"
```

## PULL

```
git pull origin dev
```

## 수정/생성 한 후에 커밋하기

```
git add .
```

## 커밋 메시지

```
git commit -m "[커밋메시지]"
```

## 푸시

```
git push origin new/mlModel
```

## branch간 이동

```
git checkout "가야하는 브렌치"
```

