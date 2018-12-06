Welcome to the culture-mc-process-docs wiki!

우선, 읽기 전에 기초 자바스크립트 문법을 익히고 오시면 좋습니다.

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
redeemResult.coloredString('cl', '시공조아') // "§c§l시공조아"를 반환합니다.
// 활용 예시
minecraftResponse.addMessage(minecraftResponse.coloredString('cl', `후원등록에 실패했습니다: ${redeemResult.getErrorReason()}`));
```

### minecraftResponse.addMessage(내용)
유저에게 보일 메시지를 추가합니다.
```javascript
redeemResult.addMessage('시공조아') // 아무것도 반환하지 않습니다.
// 활용 예시
minecraftResponse.addMessage(minecraftResponse.coloredString('cl', `후원등록에 실패했습니다: ${redeemResult.getErrorReason()}`));
```

### minecraftResponse.addConsoleCommand(명령어)
콘솔(cmd창, 버킷으로도 불림)에서 실행할 명령어를 추가합니다.
```javascript
redeemResult.addConsoleCommand('say 시공조아') // 아무것도 반환하지 않습니다.
// 활용 예시
minecraftResponse.addConsoleCommand(`캐시 충전 ${serverRequest.getUsername()} ${redeemResult.getAmount()}`);
```

