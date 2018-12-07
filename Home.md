Welcome to the culture-mc-process-docs wiki!

우선, 읽기 전에 기초 자바스크립트 문법을 익히고 오시면 좋습니다.

뭐.. 일단 천천히 쭉 내려보세요.

# 객체 설명
기본적으로, 총 3가지의 객체가 제공됩니다.
## serverRequest
사용자가 서버에 충전 요청을 한 값을 나타냅니다.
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
### serverRequest.getPinNumber()
getPinNumber은 유저가 입력한 핀 번호를 가져옵니다.
```javascript
serverRequest.getPinNumber() // "1234-1234-1234-123456"을 반환합니다.
```

## redeemResult
상품권을 시스템에서 등록한 결과를 나타냅니다.
### redeemResult.getResult()
getResult는 상품권을 등록한 결과를 나타냅니다. 성공하면 true(참), 실패하면 false(거짓)을 나타냅니다.
```javascript
// serverRequest.getPinNumber()이 '1234-1234-1234-123456'일 경우
redeemResult.getResult() // false를 반환합니다.
// serverRequest.getPinNumber()이 '4180-0000-3554-354333'일 경우(기타 유효한 번호)
redeemResult.getResult() // true를 반환합니다.
```
### redeemResult.getAmount()
상품권의 액면가를 나타냅니다. String으로 금액 또는 null을 반환합니다.
```javascript
// redeemResult.getResult()이 true일 경우
redeemResult.getAmount() // "50000"을 반환합니다.
// redeemResult.getResult()이 false일 경우
redeemResult.getAmount() // null을 반환합니다.
```
### redeemResult.getErrorReason()
상품권 등록 실패를 설명합니다. String으로 오류 내용 또는 null을 반환합니다.
```javascript
// redeemResult.getResult()이 false일 경우
redeemResult.getErrorReason() // "상품권 번호가 옮바르지 않습니다."을 반환합니다.
// redeemResult.getResult()이 true일 경우
redeemResult.getErrorReason() // null을 반환합니다.
```
### redeemResult.isHardFail()
상품권 등록 실패가 심각한 실패인지 반환합니다. true/false 또는 null을 반환합니다.

**TIP** 1111-4자리-4자리-4자리일 경우, 일반 실패, 1111-4자리-4자리-6자리일 경우 심각한 실패로 나오는 경향이 있습니다.

**주의** hardFail이 10번 발생하면, 1일 동안 컬쳐랜드 서버에서 모든 상품권 등록을 거부합니다. 따라서 hardFail이 발생 시 사용자에 대한 적절한 조치(tempban, 경고 등)을 취하시는 것을 강하게 권장합니다.

**주의** 테스트한답시고 심각한 실패를 여러 번 발생시킬 경우 정상적으로 후원을 그날 받지 못할 수도 있으니 주의하세요.
```javascript
// redeemResult.getResult()이 false일 경우
redeemResult.isHardFail() // false를 반환합니다.
// redeemResult.getResult()이 true일 경우
redeemResult.isHardFail() // null을 반환합니다.
```

## minecraftResponse
마인크래프트 서버에 보낼 응답을 나타냅니다.
### minecraftResponse.coloredString(색깔, 내용)
색깔이 적용된 String을 출력합니다. 이 때, 색깔은 `cl` 등으로 여러 개를 동시에 적을 수 있으며, 이는 `§c§l을 의미합니다.`

굳이 이 함수를 쓰지 않으셔도 색깔 있는 문자열을 출력할 수 있습니다. 다만, 코드를 보는 편의성을 위해 coloredString을 사용하는 것을 강력하게 추천드립니다. 참고로, coloredString은 단순히 색깔이 들어간 값을 반환만 합니다. 출력은 직접 addMessage로 하셔야 합니다.
```javascript
minecraftResponse.coloredString('cl', '시공조아') // "§c§l시공조아"를 반환합니다.
// 활용 예시
minecraftResponse.addMessage(minecraftResponse.coloredString('cl', `후원등록에 실패했습니다: ${redeemResult.getErrorReason()}`));
```

### minecraftResponse.addMessage(내용)
유저에게 보일 메시지를 추가합니다.
```javascript
minecraftResponse.addMessage('시공조아') // 아무것도 반환하지 않습니다.
// 활용 예시
minecraftResponse.addMessage(minecraftResponse.coloredString('cl', `후원등록에 실패했습니다: ${redeemResult.getErrorReason()}`));
```

### minecraftResponse.addConsoleCommand(명령어)
콘솔(cmd창, 버킷으로도 불림)에서 실행할 명령어를 추가합니다.
```javascript
minecraftResponse.addConsoleCommand('say 시공조아') // 아무것도 반환하지 않습니다.
// 활용 예시
minecraftResponse.addConsoleCommand(`캐시 충전 ${serverRequest.getUsername()} ${redeemResult.getAmount()}`);
```

### minecraftResponse.end()
지금까지의 모든 메시지/명령어 추가를 마치고 서버에서 실행합니다.

**주의** 반드시 마지막에 **무조건** 실행해 주세요. 그렇지 않으면 오류가 발생합니다.
```javascript
minecraftResponse.end()
```

# 그래서 어쩌라고?
> 전 프로그래밍 하나도 몰라서 못해요 ㅠㅠ

## 자바스크립트 문법
다 설명하려면 엄청 깁니다. 꼭 필요한 필수적인 것만 설명합니다.
### if문
if문은 "만약 ~~라면"입니다. 기본적으로 요렇게 생긴 녀석입니다.
```javascript
if(조건){
조건에 맞으면 실행될 일
} else {
조건에 맞지 않으면 실행될 일
}
```
필요하다면 이렇게 줄일 수도 있습니다.
```javascript
if(조건){
조건에 맞으면 실행될 일
}
```
조건이 true라면 조건에 맞을 때, false라면 조건에 맞지 않을 때의 일로 연결됩니다.

**TIP** `redeemResult.getResult()`는 자체적으로 true/false를 반환하므로, 그냥 바로 이런 식으로 쓰면 됩니다.
```javascript
if(redeemResult.getResult()){
성공 시
} else {
실패 시
}
```
### 연산자
아까 조건문을 다뤘는데, 연산자는 주어진 값을 비교해서 true/false를 반환합니다.
```javascript
if(redeemResult.getAmount() > 50000){
// 50001~ 일 경우
}
if(redeemResult.getAmount() >= 50000){
// 50000~ 일 경우
}
if(redeemResult.getAmount() < 50000){
// ~50001 일 경우
}
if(redeemResult.getAmount() <= 50000){
// ~50000 일 경우
}
if(redeemResult.getAmount() == 50000){
// 정확히 50000원 일 경우
}
```

### 문자열
문자열은 우리가 그냥 보는 글자들을 의미합니다. 그리 어렵지 않아요.
예전 자바스크립트에서는 문자를 합치면 보기 좀 힘들었지만, 최신 버전의 ECMAScript에서는 더 깔끔한 문법을 쓸 수 있어요.
```javascript
minecraftResponse.addMessage(minecraftResponse.coloredString('cl', `후원등록에 실패했습니다: ${redeemResult.getErrorReason()}`));
```
이해되셨나요? 우선 문자열은 \`으로 열려서 \`으로 닫힙니다. 그 안에 함수(redeemResult.getErrorReason() 등)이나 변수(직접 찾아보세요)를 사용할 때는 `${변수/함수}` 이렇게 쓰면 됩니다.

### 반환?
제가 아까 설명하면서, 반환이라는 말을 썼는데, 익숙하지 않으시죠?
반환은 특정 함수를 처리하고 나오는 결과입니다. 이에 대해서는 설명하기 좀 어렵네요..

# 아직도 이해되지 않았다면?
고객센터에 글을 남겨주세요. 언제든지 환영합니다!
010-5904-5262
castarnet@gmail.com