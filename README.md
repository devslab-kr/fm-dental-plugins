# FM Dental Busan 플러그인

FM 덴탈서비스 부산(https://fmdental2824.com)을 Claude에서 쓰는 공식 플러그인입니다. 이미 승인된 FM 계정으로 로그인하면 관리자, 기공소, 치과가 자기 권한 안에서 수거 업무를 조회하고 처리할 수 있습니다. 부산 서비스 전용이며 대구 서비스에는 연결되지 않습니다.

## 할 수 있는 일

- 기공소: 수거 가능한 날짜와 회차 확인, 수거 요청 등록과 수정, 내 요청 목록 보기, 거래 치과 확인과 새 거래 요청
- 치과: 거래 기공소와 가능한 회차 확인, 수거 요청 등록과 목록 보기, 기공소 연결과 홈 표시 변경
- 관리자: 접수와 업무 상태 확인, 수거 요청이 안 되는 원인 확인, 치과와 기공소와 거래처 등록, 거래 연결, 구역 만들기와 지정, 업무 취소

변경은 늘 "준비, 내용 확인, 실행" 순서로 진행합니다. 관리자의 업무 취소, 구역 만들기와 지정, 치과의 기공소 연결과 표시 변경은 FM 화면에서 직접 승인해야 실행됩니다. 같은 요청을 다시 보내도 업무가 두 번 생기지 않습니다. 배송기사 계정은 연결할 수 없습니다.

## 이렇게 말해 보세요

- "내 기공소에서 수거를 요청할 수 있는 날짜와 회차를 알려줘." (기공소)
- "우리 치과에서 내일 오전 회차로 수거 요청을 등록해 줘. 저장하기 전에 내용을 보여줘." (치과)
- "오늘 수거 진행 상황을 보여줘." (관리자)

## 설치

claude.ai와 Claude 데스크톱에서는 Claude 디렉터리의 FM Dental Busan 페이지(https://claude.ai/directory/fm-dental-busan)에서 연결합니다.

Claude Code에서는 다음을 실행합니다.

```
/plugin marketplace add devslab-kr/fm-dental-plugins
/plugin install fm-dental@fm-dental
```

처음 도구를 쓸 때 브라우저에 FM 로그인과 동의 화면이 열립니다. 비밀번호는 FM 화면에만 입력하며 Claude에 전달되지 않습니다.

관리자가 관리자 화면의 나머지 메뉴까지 다루려면 `fm-dental` 대신 관리자 전용 플러그인을 설치합니다. 자세한 내용은 [관리자 플러그인](plugins/fm-dental-admin/README.md)에 있습니다.

```
/plugin install fm-dental-admin@fm-dental
```

## 이 플러그인이 하는 통신

- 원격 MCP 서버 `https://fmdental2824.com/mcp` 하나에만 연결합니다. 사용자의 컴퓨터에서 프로그램이나 훅을 실행하지 않습니다.
- 요청한 업무에 필요한 입력이 FM으로 가고, 권한 안의 결과(기공소와 치과 이름, 담당자, 연락처, 주소, 수거 날짜와 상태 등)가 Claude 대화로 돌아옵니다.
- 로그인은 OAuth 2.1(PKCE)로 하고, FM은 토큰을 해시로만 저장합니다.
- 연결은 FM에서 언제든 끊을 수 있습니다. 기공소와 치과는 내 정보 > AI 도구 연결, 관리자는 계정 보안 > AI 도구 연결입니다.
- 상품 구매나 결제 기능은 없습니다.

개인정보 처리방침: https://fmdental2824.com/privacy
이용약관: https://fmdental2824.com/terms

## 문의

support@fmdental2824.com, 010-2867-2811, 010-3876-2824

---

# English

The official FM Dental Busan plugin for Claude. FM Dental is a dental-lab pickup and delivery service in Busan, Korea (https://fmdental2824.com). Sign in with an existing approved FM account; the plugin never creates accounts. The service and its data are in Korean.

## What it does

- Dental laboratories: see available pickup dates and runs, list, create and edit pickup requests, see partner clinics and request a new partnership.
- Dental clinics: see partner laboratories and available runs, list and create pickup requests, connect a laboratory or change which ones are shown.
- Administrators: see intake and job status, find out why a pickup cannot be requested, register clinics, laboratories and billing customers, link clinics and laboratories, create and assign zones, and cancel jobs.

Each person can only reach what their own FM role and organization allow. Every change is prepared and shown for review before it runs. Job cancellation, zone creation and assignment, and a clinic's laboratory connection changes also need direct approval on the FM website.

## Example prompts

- "Which dates and runs can my laboratory request a pickup for?" (laboratory)
- "Register a pickup for our clinic on tomorrow's morning run. Show me the details before saving." (clinic)
- "Show me today's pickup progress." (administrator)

## Setup

In claude.ai or Claude Desktop, connect from the FM Dental Busan page in the Claude directory (https://claude.ai/directory/fm-dental-busan). In Claude Code, run the two commands in the Korean section above. The FM sign-in and consent page opens in the browser on first use.

## What it connects to

The plugin bundles one skill and one remote MCP server, `https://fmdental2824.com/mcp`. It runs no local programs or hooks. Tool inputs go to FM, and results the account may see (laboratory and clinic names, contact people, phone numbers, addresses, pickup dates and status) return to the Claude conversation. Sign-in uses OAuth 2.1 with PKCE, and the connection can be removed in FM at any time. There are no purchases or payments.

Privacy policy: https://fmdental2824.com/privacy
Terms: https://fmdental2824.com/terms
Support: support@fmdental2824.com

## License

MIT
