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

## 개인정보

개인정보 처리방침: https://fmdental2824.com/privacy
