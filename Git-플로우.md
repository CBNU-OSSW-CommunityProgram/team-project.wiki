# 컨벤션

## 📌Commit 네이밍

> 커밋 메세지 적는 법
```
[타입] : (#이슈번호) - 내용

예시) [Feat] : (#3) - 커리큘럼 추가
```
_이슈가 없을 경우 적지 않아도 됩니다._

<br>

> 타입 종류
```
Feat : 새로운 기능 추가
Fix : 버그 수정
Refactor : 코드 리팩토링
Style : 코드 변경이 없는 경우 - 세미콜론 누락, 코드 포맷팅
```

## 📌Branch 네이밍
**{Feat | Fix | Refactor}/{본인이름}#{이슈번호}**
```
기능추가 : Feat/juyeoeng#2
버그수정 : Fix/kingyong#14
리팩토링 : Refactor/kingyong#5
```

## 📌Pull Request 컨벤션
```
1. PR의 목적을 한 문장으로 요약
2. 피드백 받기를 원하는 부분이 있다면 명시
```