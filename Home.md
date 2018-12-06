Welcome to the culture-mc-process-docs wiki!

우선, 읽기 전에 기초 자바스크립트 문법을 익히고 오시면 좋습니다.

기본적으로, 총 3가지의 객체가 제공됩니다.
## serverRequest
### serverRequest.getUsername()
getUsername은 충전을 요청한 유저의 IGN(닉네임)을 반환합니다.
```javascript
serverRequest.getUsername() // "Sky_Castar"를 반환합니다.
```
### serverRequest.getUuid()
getUsername은 충전을 요청한 유저의 UUID를 반환합니다.

**주의** 서버에서 NOUUID 버전을 사용하는 경우, null이 반환되는데, **이 null은 String입니다.**

1.12.2 서버
```javascript
serverRequest.getUuid() // "08465def-d198-411d-bcb9-0a77434131c1"을 반환합니다.
```
1.5.2 서버
```javascript
serverRequest.getUuid() // "null"을 반환합니다.
```