# 컨벤션

## 📌변수 네이밍

```
1. 변수명 - keMel 예시) const issueNum = 50;
2. 클래스, 함수명 - PasCal 예시) function AddIssue()
```

## 📌Commit 네이밍

> 커밋 메세지 적는 법
```
[타입] : (#이슈번호) - 내용

예시) [Feat] : (#3) - 커리큘럼 추가
```
_이슈가 없을 경우 이슈번호를 적지 않아도 됩니다._
```
예시) [Feat] - 커리큘럼 추가(콜론 주의 !!!)
```

<br>

> 타입 종류
```
Feat : 새로운 기능 추가
Fix : 버그 수정
Refactor : 코드 리팩토링
Style : 코드 변경이 없는 경우 - 세미콜론 누락, 코드 포맷팅
Chore : 잡일 예를 들어서 파일 구조 변경, 파일 이동할 때 사용한다.
Doc : readme 등 문서 작업 시에 사용한다.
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