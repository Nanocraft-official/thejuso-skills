# TheJuso (`더주소`) — AI Agent Skills, Zero-Key Remote MCP & SDK Reference

Official public distribution repository for **TheJuso** ([https://thejuso.kr](https://thejuso.kr)) AI agent skills, Zero-Key Remote MCP (`v1.5`), and SDK quickstarts.

Authoritative South Korean address ground truth built on official Ministry of the Interior and Safety (MOIS) datasets:
- **25-digit Building Management ID** (`건물관리번호`) & 5-digit postal codes
- **Official MOIS Romanized English addresses** & 35-character cross-border carrier line formatting
- **2026 Administrative Reorganization & Interval History** (`Address Transition` for Incheon 48,440 & Seoul Jongno-gu 23,753 addresses)
- **Korea Customs PCCC** (`개인통관고유부호`) renewal & shipping postcode checks

---

## 1. Install the Agent Skill (`skills.sh`)

```bash
npx skills add Nanocraft-official/thejuso-skills
```

Skill definition: [`skills/thejuso-korean-address/SKILL.md`](./skills/thejuso-korean-address/SKILL.md)

---

## 2. Connect Zero-Key Remote MCP (`https://thejuso.kr/mcp`)

No API key, account signup, or billing card required.

### Claude Code

```bash
claude mcp add --transport http thejuso https://thejuso.kr/mcp
```

### Cursor · Antigravity · Claude Desktop (`mcp.json`)

```json
{
  "mcpServers": {
    "thejuso": {
      "type": "streamable-http",
      "url": "https://thejuso.kr/mcp"
    }
  }
}
```

### Local stdio MCP CLI

```bash
npx -y @thejuso/mcp
```

---

## 3. Zero-Dependency SDKs (`v1.5.0`)

- **TypeScript / JavaScript**: `npm install @thejuso/address`
- **MCP CLI**: `npx -y @thejuso/mcp`
- **Python**: `pip install thejuso` (optional Zero-PII Batch Envelope: `pip install "thejuso[batch]"`)

---

## 4. Machine-Readable Endpoints & Documentation

- Developer Hub & Interactive Playground: [https://thejuso.kr/developers](https://thejuso.kr/developers)
- OpenAPI 3.1.0 Spec: [https://thejuso.kr/openapi.json](https://thejuso.kr/openapi.json)
- A2A Agent Card: [https://thejuso.kr/.well-known/agent-card.json](https://thejuso.kr/.well-known/agent-card.json)
- LLM Index: [https://thejuso.kr/llms.txt](https://thejuso.kr/llms.txt)
- Terms & Public Data Attribution: [https://thejuso.kr/terms](https://thejuso.kr/terms)

---

## 한국어 안내

더주소(`https://thejuso.kr`)의 공개 AI 에이전트 스킬 및 MCP/SDK 안내 저장소입니다.  
에이전트에 한국 주소 정규화·25자리 건물관리번호·영문 배송주소·행정구역 개편 이력·개인통관고유부호(PCCC) 검증 규약을 바로 설치할 수 있습니다.

```bash
npx skills add Nanocraft-official/thejuso-skills
```

자세한 API 명세와 플레이그라운드는 [더주소 개발자 허브](https://thejuso.kr/developers)에서 확인하세요.
