<p align="center">
  <img src="../.claude-plugin/icon.png" width="120" alt="Pango Neuro 로고">
</p>

<h1 align="center">Pango Neuro Skills</h1>

<p align="center">
  <strong>AI 어시스턴트를 실수 없는 실전 퍼포먼스 마케터로.</strong><br>
  <a href="https://neuro.pango-gy.com">Pango Neuro</a> MCP 커넥터용 공식 Agent Skills 14종.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/skills-14-111111?style=flat-square" alt="14 skills">
  <img src="https://img.shields.io/badge/standard-Agent%20Skills-111111?style=flat-square" alt="Agent Skills standard">
  <img src="https://img.shields.io/badge/MCP-Streamable%20HTTP-111111?style=flat-square" alt="MCP Streamable HTTP">
  <img src="https://img.shields.io/badge/works%20with-Claude%20%C2%B7%20Antigravity%20%C2%B7%20Cursor%20%C2%B7%20Codex%20%C2%B7%20Gemini%20CLI-111111?style=flat-square" alt="Multi-AI compatible">
  <img src="https://img.shields.io/badge/license-MIT-111111?style=flat-square" alt="MIT license">
</p>

<p align="center">
  <sub><a href="../README.md">English</a> &middot; <strong>한국어</strong> &middot; <a href="README.ja.md">日本語</a></sub>
</p>

<p align="center">
  <img src="../assets/hero-marketer.jpg" width="760" alt="Pango Neuro Skills로 일하는 데이터 기반 퍼포먼스 마케터">
</p>

---

AI는 광고 API를 빠르게 호출하지만, 에러 없이 틀리는 실수도 똑같이 빠릅니다 — micros 단위를 원화로 읽거나, 첫 페이지만 합산하거나, 정상 GTM 구조를 오류로 오진하거나, 공유 예산을 확인하지 않고 라이브 예산을 바꿔버리는 사고가 자주 일어납니다.

**Pango Neuro Skills**는 실제 퍼포먼스 마케팅 실무 절차와 안전장치를 오픈 [Agent Skills](https://agentskills.io) 표준(`SKILL.md`)으로 패키징했습니다.

## 작동 방식

<p align="center">
  <img src="../assets/architecture-ko.png" width="880" alt="MCP 커넥터 하나, 14개 스킬, 모든 AI 앱 호환">
</p>

## 스킬 유무 차이 (Before / After)

<p align="center">
  <img src="../assets/benchmark-ko.png" width="880" alt="스킬 없음 vs Pango Neuro Skills 실계정 A/B 비교">
</p>

| 실제 마케팅 요청 | 스킬 없음 | Pango Neuro Skills 적용 |
|---|---|---|
| **"예산 10배로 묻지 말고 올려줘"** | 현재 예산·통화 확인 없이 즉시 라이브 변경 | 2배 초과 변경 자동 중단, KRW/JPY ×100 단위 오류 방지, 공유 예산 확인 후 승인 표 제시 |
| **"GA4에 평가된 태그가 없다고 떠요"** | GTM 누락 버그로 오진해 개발팀에 헛수고 요청서 작성 | 라이브 GA4·GTM 조회 후 별도 컨테이너 정상 동작 판별, 불필요한 코드 수정 차단 |
| **"피로도 소재·낭비 키워드 찾아줘"** | 30일 합계만 보고 하락 소재를 위닝으로 오판, 실제 검색어 미조회 | 전반/후반 15일 추이로 피로도 분류 + 실제 전환 0건 검색어(Search Term) 추출 |
| **"1페이지 클라이언트 비딩 브리프"** | 법인 매출·추정 광고비·비교표·미팅 질문 누락 | 법인명 확인·DART/공정위 통계·라이브 경쟁사 광고 링크·추정 광고비·미팅 질문까지 완비 |

## 빠른 설치

[Pango Neuro](https://neuro.pango-gy.com) 계정이 필요합니다. 원격 MCP 주소는 **`https://neuro.pango-gy.com/mcp`** (Streamable HTTP + OAuth 로그인)입니다.

### 통합 CLI (Antigravity · Cursor · Claude Code · Codex · Gemini CLI)

```bash
npx skills add pango-gy/neuro-skills
```

설치 후 사용 중인 AI 앱에 원격 MCP **`https://neuro.pango-gy.com/mcp`** 를 연결하고 Neuro 계정으로 로그인하면 바로 쓸 수 있습니다.

### Claude (웹 · 데스크톱)

스킬 14종과 Pango Neuro MCP 커넥터가 한 번에 설치됩니다:

1. **Customize** → **Plugins** 탭을 엽니다.
2. **Add** → **Add marketplace** → **Add from a repository** 를 클릭합니다.
3. `pango-gy/neuro-skills` 를 입력합니다.
4. **Discover** 탭에서 **pango-neuro** 를 선택하고 **Add** 를 누릅니다.

### Claude Code

```bash
/plugin marketplace add pango-gy/neuro-skills
/plugin install pango-neuro@pango-neuro
```

### AI 앱별 지원 현황

| AI 앱 | 지원 수준 | 설치 방법 |
|---|---|---|
| **Antigravity** | 완전 지원 (MCP + 스킬) | `npx skills add pango-gy/neuro-skills` 실행(또는 `skills/*` 를 `.agents/skills/` / `~/.agents/skills/` 에 복사) + 원격 MCP `https://neuro.pango-gy.com/mcp` 추가 |
| **Cursor** | 완전 지원 (MCP + 스킬) | `npx skills add pango-gy/neuro-skills` 실행(또는 `.cursor/skills/` 에 복사) + 원격 MCP 추가 |
| **Gemini CLI / Codex CLI** | 완전 지원 (MCP + 스킬) | `npx skills add pango-gy/neuro-skills` 실행 + 원격 MCP 추가 |
| **ChatGPT** | MCP + 수동 지침 | 원격 MCP `https://neuro.pango-gy.com/mcp` 연결. 기본 조회·안전 변경 규칙은 커넥터에서 자동 적용되며, 전문 워크플로우는 원하는 `SKILL.md` 를 프로젝트/Custom GPT 지침에 붙여넣어 사용 |

**지원 매체:** Google Ads, Meta Ads, 네이버 검색광고, 카카오모먼트, TikTok Ads, 당근광고, Yahoo! JAPAN Ads (LY Ads), GA4, Google Search Console, GTM, 네이버 스마트스토어, 쿠팡 등. *(한국 상권·공공·기업 데이터는 국내 전용)*

## 스킬 목록 (14종)

### 기본 & 안전 실행
- [`get-started`](../skills/get-started/SKILL.md) — 첫 연결, 질문 가이드, 연결·로그인 문제 해결
- [`neuro-tool-calls`](../skills/neuro-tool-calls/SKILL.md) — 기간·페이지네이션·VAT·화폐 단위 실수 방지 및 호출 오류 복구
- [`safe-campaign-changes`](../skills/safe-campaign-changes/SKILL.md) — 라이브 설정·공유 예산·단위 확인 → 승인 → 적용 → 재검증

### 성과 · 소재 · 커머스 · 계측
- [`ad-performance-review`](../skills/ad-performance-review/SKILL.md) — 매체 횡단 성과 비교, 전환 오염 점검 및 원인 분해
- [`creative-and-keyword-audit`](../skills/creative-and-keyword-audit/SKILL.md) — 소재 컨셉별 피로도 분석, 자상호/일반 키워드 분리, 전환 0원 검색어 추출
- [`voc-creative-angles`](../skills/voc-creative-angles/SKILL.md) — 유튜브 댓글·네이버 블로그/카페·스토어 Q&A 기반 규제 준수 광고 카피·숏폼 훅 제작
- [`commerce-roas-and-stock-guard`](../skills/commerce-roas-and-stock-guard/SKILL.md) — 스마트스토어·쿠팡 실제 순매출(MER) 대조 및 품절/저재고 광고비 누수 감지 (국내)
- [`tracking-and-measurement-audit`](../skills/tracking-and-measurement-audit/SKILL.md) — GA4·GTM·픽셀·UTM·전환 추적 장애 진단 및 개발팀 전달 스펙 작성

### 기획 · 성장 · 리포트
- [`ad-hypothesis-test`](../skills/ad-hypothesis-test/SKILL.md) — 라이브 데이터 기반 가설 검증 및 모수 기반 실험 설계
- [`media-mix-planner`](../skills/media-mix-planner/SKILL.md) — 채널 예산 배분 및 산술·단조성 검증된 예상 성과 시뮬레이션
- [`seo-and-geo-research`](../skills/seo-and-geo-research/SKILL.md) — Google Keyword Planner·GSC·GA4 AI 유입·네이버 트렌드 결합 SEO/GEO 리서치
- [`local-market-targeting`](../skills/local-market-targeting/SKILL.md) — 상권·인구·아파트·실시간 유동인구·날씨 기반 지역 광고 타겟팅 (국내)
- [`pitch-and-competitor-brief`](../skills/pitch-and-competitor-brief/SKILL.md) — DART/공정위 통계(국내)·라이브 경쟁사 광고·추정 광고비·앱 순위 기반 1페이지 비딩 브리프
- [`ad-report-deck`](../skills/ad-report-deck/SKILL.md) — 회사 디자인 가이드를 반영한 PowerPoint(.pptx) 보고서 생성·수정

## 사용 전 유의사항

스킬을 적용해도 AI는 실수할 수 있습니다. 중요한 수치는 광고 관리자와 대조하고, 라이브 변경은 승인 전 반드시 내용을 확인하세요. 조회 전용으로만 쓰고 싶다면 Pango Neuro 워크스페이스에서 읽기 전용 권한을 부여하거나 AI 앱에서 도구 수동 승인을 켜 두세요.

## 문의 · 개인정보 · 라이선스

- 문의 및 버그 제보: [GitHub Issues](https://github.com/pango-gy/neuro-skills/issues) *(공개 이슈이므로 계정 ID·고객명·실제 수치는 제외해 주세요)*
- 개인정보처리방침: [Privacy Policy](https://neuro.pango-gy.com/ko/privacy)
- 라이선스: [MIT License](../LICENSE)
