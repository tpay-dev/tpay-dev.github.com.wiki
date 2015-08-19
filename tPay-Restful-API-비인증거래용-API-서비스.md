#1. 목적
특정 업종에 한해 허용되는 비인증거래의 간편한 구현을 위한 API 제공 서비스
#2. 특징
* REST API 를 통해 결제 지원 (기존의 Page 이동 없이 앱이나 웹 자체에서 구현 가능)
* 다양한 플랫폼에서 범용으로 쉽게 사용 가능
* Request & Response 데이터포맷은 JSON 포맷을 이용 (6. JSON 포맷을 통한 API Request 및 Response 샘플 참조)
#3. API Operation

## (1)API Operation information
*tPay REST API 는 현재 라이브 환경만 제공합니다. 테스트용 환경은 제공하지 않습니다. 
*Endpoint URL(라이브) : https://webtx.tpay.co.kr/api/v1/{API}

## (2)API 인증
* 모든 API 요청 인증은 mid 와 api_key 를 통하여 이루어지며, mid 및 api_key 는 tPay 가맹점가입시 발급됩니다.

## (3)API Process Flow


￼￼￼￼￼￼￼￼￼
가맹점에서 서비스 구현 시(Web 혹은 App) 사용자의 결제요청은 가맹점 Server 로 요청 받아
tPay 서버(webtx.tpay.co.kr)로 요청하는 방식이 되어야 합니다.
반드시 위의 Flow 와 같이 1, 2 구간을 거쳐 결제요청을 하셔야 합니다.
가맹점 API_KEY 는 절대 노출되어선 안됩니다.
-
- -Welcome to the tpay-dev.github.com wiki!
