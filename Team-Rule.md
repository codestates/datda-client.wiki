# 팀 
---

## 1. 생활 규칙 
- 오후 12시 전에 컴퓨터 끄기
- 밥 제 때 먹기 
- 최소 6시간 이상은 자기 
- Dev Meeting 은 오후6시 까지 그래서 

## 2. 코드 스타일 

- 조건문, 반복문 
```js 
if (조건문) {'안녕'}
for (조건문) {'안녕'}
```

- 함수 호출 시 
```js 
add() => O / add () => X
```

- 객체 사용 시 중괄호 안에 띄어쓰기 X
```js
let obj = {name: '김코딩'}

let obj2 = {
  name: '김코딩',
  age: 20
}
```

- 구조분해할당 시 괄호 안에 객체 한 칸 씩 띄어쓰기
```js
{ props } 
```

- 들여쓰기 2칸 
- 변수 설정 시 var 금지 
- 변수 생성 시 camelCase 사용하기 

## 3. Node Version, NPM Version
#### v12.18.3
#### 6.14.6
## 4. React Version 
#### 17.0.1

## 5. Commit Message
* [CLIENT/SERVER(대문자)] [기능 키워드(대문자)] 작업내용
* 기능 키워드 : 
```
FIX : 수정
ADD : 추가
REMOVE : 삭제
USE : 특별히 무엇인가를 사용해 구현
REFACTOR : 전면 수정했을 떄
SIMPLIFY : 코드를 단순화
```
ex) [CLIENT] [FIX] 맵 API 수정
<br>
ex) [CLIENT] [ADD] 컴포넌트에 상태 추가
<br>

```출처: "https://blog.ull.im/engineering/2019/03/10/logs-on-git.html"```

## 6. branch naming
* git checkout -b feature/#12/client
* git checkout -b feature/#12/server

