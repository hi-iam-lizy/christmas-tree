# 크리스마스 편지 트리

내 트리를 만들어 링크를 보내면, 친구들이 장식과 함께 편지를 걸어 주는 3D 웹 서비스예요.

- 배포: Cloudflare Workers (정적 파일, `wrangler.jsonc`) — `/t/<트리주소>`는 `index.html`로 열려요
- 데이터: Supabase 프로젝트 `letter-tree` (편지·트리·암호 해시·이메일)
- 관리자 페이지: `/admin` — 관리자 암호를 정하기 전까지는 아무도 들어갈 수 없어요
  - 관리자 암호 정하기: Supabase 대시보드 SQL 편집기에서 `select public.set_admin_password('8자 이상 암호');`

## 크레딧
- 3D 트리: "Christmas tree" by photon (that one larry), model by MARK2580, commissioned by hugoliveira289 — CC BY 4.0
- 장식: Christmas Pink Glitter Ball by kons127 · Christmas Bell by giga · Christmas Sock by QuantumBerry · Christmas Gift Box by Jerovdl — 모두 CC BY 4.0 (색과 크기를 바꿔 사용)
- 글꼴: 개구쟁이체(JIKJISOFT, OFL) · 감자꽃(YoonDesign, OFL) · 고운돋움(류양희, OFL)
