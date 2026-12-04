# Session Cookie Rotation 정리

## 핵심 요약

- 로그인 전 sid를 즉시 끊어 session fixation 위험을 줄인다.
- 보안 경계 변경에 grace window를 적용하면 탈취한 이전 sid가 계속 유효해진다.
- 로그인·권한 상승·재인증에서는 이전 sid를 즉시 폐기한다.

## 개념 설명

Session Cookie Rotation은 로그인, 권한 상승, 재인증 같은 보안 경계 변경과 주기적 갱신 시점에 session id를 새 난수로 교체하는 운영이다.

보안 경계가 바뀌면 새 sid를 발급한 뒤 이전 sid를 즉시 폐기한다. 주기적 갱신의 동시 요청에만 짧은 grace window를 둘 수 있으며 권한 변경 전 sid에는 적용하지 않는다.

## 예시

```text
login / privilege elevation / reauthentication:
  issue new sid -> copy allowed state -> invalidate old sid immediately

periodic renewal timeout:
  issue new sid -> optional short grace window for in-flight requests only

Set-Cookie: __Host-sid=new_random; HttpOnly; Secure; SameSite=Lax; Path=/
```

로그인과 권한 상승에서는 session fixation을 막기 위해 이전 sid를 즉시 무효화한다. grace window는 같은 권한의 주기적 갱신 중 이미 전송된 요청을 처리할 때만 제한적으로 사용한다.

## 면접 답변 예시

> 주기적 갱신으로 오래 노출된 sid의 사용 시간을 제한한다. Domain·Path 설정 오류는 다른 앱에 cookie를 노출할 수 있다. `__Host-` prefix, HttpOnly, Secure, SameSite와 Path를 함께 검증한다.

## 장점

- 권한 상승 시 이전 권한의 세션과 새 보안 경계를 분리한다.

## 단점

- 주기적 갱신에서 동시 요청 처리가 없으면 정상 요청이 갑자기 로그아웃될 수 있다.

## 주의사항 / 실무 팁

- 주기적 갱신 grace window의 대상과 최대 시간을 별도로 정한다.
