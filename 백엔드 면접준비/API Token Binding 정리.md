# API Token Binding 정리

## 핵심 요약

- bearer token 탈취 피해 범위를 줄인다.
- 클라이언트 키 관리가 약하면 binding 효과가 작다.
- 고위험 scope부터 token binding을 적용한다.

## 개념 설명

API Token Binding은 access token을 클라이언트가 보유한 key나 mTLS certificate에 묶어 token 문자열만 탈취한 공격자의 재사용을 줄이는 sender-constrained 방식이다.

토큰에는 confirmation claim을 넣고 서버는 요청마다 DPoP proof나 mTLS 인증서 지문이 token claim과 맞는지 확인한다.

## 예시

```json
{
  "access_token": "...",
  "cnf": {"jkt": "thumbprint-of-client-key"}
}
```

`cnf` claim이 있으면 토큰 문자열만 훔친 공격자는 대응되는 개인키 없이 API를 호출할 수 없다.

## 면접 답변 예시

> Token binding은 access token과 client가 가진 key를 묶어 요청마다 소유 증명을 요구하는 방식입니다. DPoP를 쓰면 resource server는 proof의 signature, public-key thumbprint, HTTP method·URI, 발급 시각과 replay 식별자를 검증하고 token의 `cnf` claim과 같은 key인지 확인합니다. mTLS 방식은 certificate와 token binding을 검증하되 TLS termination 뒤에도 신뢰할 수 있는 연결 정보만 전달해야 합니다. Client key 보호, rotation과 기기 교체 복구를 먼저 설계하고 고위험 scope부터 적용하며 proof replay와 binding failure를 별도 지표로 봅니다.

## 장점

- 고위험 API에 추가 소유 증명을 요구할 수 있다.

## 단점

- 프록시와 TLS 종료 구조에 따라 인증서 정보 전달이 복잡하다.

## 주의사항 / 실무 팁

- 키 분실과 기기 교체 복구 흐름을 준비한다.
