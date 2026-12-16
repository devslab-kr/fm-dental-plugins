# FM 덴탈서비스 플러그인

FM 덴탈서비스(https://fmdental2824.com)를 Claude에서 쓰는 공식 플러그인입니다. 이미 승인된 FM 계정으로 로그인하면, 관리자와 기공소와 치과가 자기 권한 안에서 수거 요청과 진행 상황을 조회하고 처리할 수 있습니다.

## 할 수 있는 일

- 기공소: 수거 가능한 날짜와 회차 확인, 수거 요청 등록과 수정, 내 요청 목록 보기
- 치과: 거래 기공소와 가능한 회차 확인, 수거 요청 등록
- 관리자: 오늘 수거 진행 상황 확인, 잘못 등록된 업무 취소(FM 화면에서 직접 승인해야 실행)

변경은 늘 "준비 → 내용 확인 → 실행" 순서로 진행합니다. 같은 요청을 다시 보내도 업무가 두 번 생기지 않습니다. 배송기사 계정은 연결할 수 없습니다.

## 설치

Claude Code:

```
/plugin marketplace add devslab-kr/fm-dental-plugins
/plugin install fm-dental@fm-dental
```

설치하면 `fm-dental` MCP 서버(`https://fmdental2824.com/mcp`)가 추가됩니다. 처음 도구를 쓸 때 브라우저에 FM 로그인과 동의 화면이 열립니다. 비밀번호와 토큰은 Claude에 전달되지 않습니다.

claude.ai와 Claude 데스크톱에서는 설정의 커넥터에서 같은 주소를 추가해 쓸 수 있습니다.

## 개인정보와 보안

- 개인정보 처리방침: https://fmdental2824.com/privacy
- 이용약관: https://fmdental2824.com/terms
- 로그인은 OAuth 2.1(PKCE)로 하고, FM은 토큰을 해시로만 저장합니다. 연결은 FM의 내 정보 또는 보안 설정에서 언제든 끊을 수 있습니다.
- 이 플러그인으로는 상품 구매나 결제를 하지 않습니다.

## 문의

FM 덴탈서비스 홈페이지(https://fmdental2824.com)의 운영 담당자 연락처로 문의해 주세요.

---

## English

The official FM Dental plugin for Claude. FM Dental is a dental-lab pickup and delivery service in Busan, Korea. After signing in with an existing approved FM account through OAuth, administrators, dental laboratories and dental clinics can look up pickup slots, list and create pickup requests, and review today's progress, limited to what their own FM role and organization allow. Every change is prepared and shown for review before it runs, and administrator cancellations also require approval inside FM. The plugin adds the remote MCP server `https://fmdental2824.com/mcp` and a skill that guides Claude through this flow. It does not create accounts, ask for passwords, or offer purchases. The service and its data are in Korean.

Privacy policy: https://fmdental2824.com/privacy · Terms: https://fmdental2824.com/terms

## License

MIT
