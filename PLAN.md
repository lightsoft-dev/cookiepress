# Cookiepress — 인라인 편집 WYSIWYG CMS (워드프레스급) 풀 빌드 플랜

## Context

`/Users/zimin/lightsoft-projects/cookiepress`는 빈 디렉토리. 그린필드.

목표는 **워드프레스급 CMS를 처음부터 풀 빌드**하되, 편집 경험은 **"보이는 그대로(WYSIWYG) — 실제 사이트 위에서 인라인 편집"** 으로 만든다. 셀프호스팅(VM) 배포.

핵심 차별점:
- WP Gutenberg는 "에디터 화면"이 있고 프론트는 별도 렌더 → 두 화면이 다름
- Cookiepress는 **같은 페이지 = 에디터** 모델. 로그인한 편집자가 사이트 위에서 클릭하면 그 자리에서 수정되고 즉시 반영된다. (Sanity Visual Editing / TinaCMS 패턴)

MVP 포함: 블로그 + 페이지 빌더, 멀티사이트(테넌트), 리비전 히스토리
MVP 제외: i18n 다국어, 실시간 공동 편집(Yjs)

---

## 아키텍처 한 줄 요약

같은 React 컴포넌트 트리를 두 모드로 렌더한다: **view 모드(정적 렌더)** 와 **edit 모드(편집자가 같은 URL에 `?edit=1` 진입 + admin 오버레이 + contentEditable)**. 콘텐츠는 블록 트리 JSON으로 Postgres에 저장. 옵티미스틱 업데이트로 즉시 화면 반영, debounced 저장, 발행 시 Next.js 캐시 무효화.

---

## 기술 스택

| 레이어 | 선택 | 이유 |
|---|---|---|
| 프레임워크 | **Next.js 15 (App Router)** | SSR/SSG/ISR로 SEO + 발행 후 정적 캐시, RSC로 빠른 페이지, 같은 코드로 view/edit 모드 |
| 언어 | TypeScript | CMS 스키마 안정성 |
| 에디터 코어 | **TipTap v2 (ProseMirror 기반)** | headless, NodeView로 임의 React 컴포넌트를 contentEditable 안에서 렌더 → 인라인 편집의 사실상 표준 |
| 페이지 빌더 블록 | TipTap의 Block 노드 + 자체 BlockRenderer | 한 컴포넌트가 view/edit 모두 담당 |
| 스타일 | Tailwind CSS + CSS 변수 토큰 | 테마 시스템 기반 |
| 상태 | Zustand (편집 세션) + TanStack Query (서버) | 가벼움, 옵티미스틱 패턴 명확 |
| DB | **Postgres** + Prisma ORM | JSONB로 블록 트리, 풀텍스트 검색, 안정성 |
| 인증 | Auth.js (NextAuth) + 이메일/패스워드 | 셀프호스팅에 부담 없음 |
| 미디어 | **MinIO (S3 호환)** + sharp 기반 변환 | 같은 VM/Docker에서 셀프호스팅, S3 API 호환으로 후일 외부 이전 쉬움 |
| 캐시/큐 | Redis | 세션, 미디어 변환 큐, 예약 발행(추후) |
| 배포 | **Docker Compose + Caddy** | VM에 `docker compose up` 한 방. Caddy가 자동 HTTPS |
| 멀티사이트 | 도메인 라우팅 + `site_id` 스코핑 | Next.js middleware에서 호스트→site_id 해석 |

검토했으나 채택 안 함:
- Lexical: 빠르지만 NodeView/Plugin 생태계가 TipTap만큼 성숙하지 않음
- Slate: React 종속 + 무거움
- BlockNote: 블로그 글에는 좋지만 페이지 빌더 자유 레이아웃에는 부족
- 기존 Headless CMS(Payload/Sanity/Tina): 사용자가 "처음부터 풀 빌드" 선택

---

## 데이터 모델 (Prisma 스키마 개요)

핵심은 **블록 트리 JSON**. WP의 `post_content` HTML 대신, Gutenberg 스타일 블록을 정규화된 트리로 저장.

```prisma
model Site {
  id        String   @id @default(cuid())
  slug      String   @unique          // "marketing", "blog-team"
  name      String
  domains   Domain[]                  // 멀티 도메인 (사이트당 N개)
  theme     Json                      // 디자인 토큰
  pages     Page[]
  posts     Post[]
  media     Media[]
}

model Domain { id String @id; host String @unique; siteId String; site Site @relation(...) }

model User { id String @id; email String @unique; passwordHash String; memberships Membership[] }
model Membership { userId String; siteId String; role Role  /* OWNER, EDITOR, AUTHOR */ }

model Page {
  id        String   @id @default(cuid())
  siteId    String
  slug      String                    // "/", "/about", "/pricing"
  title     String
  status    PageStatus                // DRAFT, PUBLISHED
  draft     Json                      // 현재 편집중 블록 트리
  published Json?                     // 발행된 블록 트리 (view 모드가 읽음)
  publishedAt DateTime?
  revisions Revision[]
  @@unique([siteId, slug])
}

model Post {
  // Page와 유사 + author, excerpt, coverMediaId, categories, tags, publishedAt
}

model Revision {
  id         String   @id @default(cuid())
  pageId     String?  // or postId
  postId     String?
  content    Json     // 그 시점 블록 트리 스냅샷
  authorId   String
  message    String?  // 옵션: 변경 요약
  createdAt  DateTime @default(now())
}

model Media {
  id        String   @id @default(cuid())
  siteId    String
  key       String   // MinIO object key
  mime      String
  width     Int?
  height    Int?
  alt       String?
}
```

블록 트리 JSON 예시 (TipTap의 ProseMirror JSON 호환):
```json
{
  "type": "doc",
  "content": [
    {"type": "hero", "attrs": {"bg": "media:abc123"}, "content": [
      {"type": "heading", "attrs": {"level": 1}, "content": [{"type": "text", "text": "안녕"}]}
    ]},
    {"type": "paragraph", "content": [{"type": "text", "text": "본문..."}]}
  ]
}
```

---

## 렌더링·편집 통합 아키텍처 (핵심)

### 1. BlockRegistry
한 곳에 모든 블록 정의를 등록:
```ts
// /lib/blocks/registry.ts
export const blocks = {
  paragraph: { view: ParagraphView, edit: ParagraphEdit, schema: paragraphSchema /* TipTap node spec */ },
  heading:   { view: HeadingView,   edit: HeadingEdit,   schema: headingSchema },
  hero:      { view: HeroView,      edit: HeroEdit,      schema: heroSchema },
  image:     { ... },
  // ...
};
```

### 2. BlockRenderer (view 모드)
RSC에서 `published` JSON을 받아 재귀 렌더. `<HeadingView level={...}>{children}</HeadingView>`. 정적 HTML로 SSR/캐시.

### 3. EditableCanvas (edit 모드)
같은 페이지에 `?edit=1` 진입 시 (또는 `/admin/edit/[siteSlug]/[...path]`):
- 클라이언트 컴포넌트로 부팅
- TipTap Editor를 페이지 전체 doc으로 초기화 (스키마 = BlockRegistry에서 생성)
- 각 블록은 TipTap **NodeView**로 매핑 → `*Edit` 컴포넌트가 contentEditable 안에서 렌더
- 편집자에게는 view와 시각적으로 동일하되, 호버 시 +/삭제/이동 핸들과 사이드 패널이 뜬다

### 4. 즉시 반영 + 저장 흐름
1. 사용자가 텍스트 수정/블록 추가 → TipTap 트랜잭션 발생
2. Zustand store가 즉시 트리 업데이트 → 화면은 그 자리에서 바뀜 (옵티미스틱)
3. 디바운스(700ms) PATCH `/api/pages/[id]/draft` → Postgres `draft` 컬럼 업데이트
4. 30초마다 또는 명시적 "발행" 클릭 → `published = draft`, `Revision` 행 생성, `revalidateTag('page:'+id)` 호출 → 다음 view 요청부터 새 내용

### 5. Admin Bar
편집자 로그인 시 모든 사이트 페이지 상단에 얇은 바: "편집", "리비전", "발행 상태", "새 페이지". WP의 admin bar와 동일 컨셉.

---

## 멀티사이트 (Multi-tenant)

- Next.js `middleware.ts`에서 `Host` 헤더 → `Domain` 조회 → `x-site-id` 헤더 주입
- 모든 DB 쿼리는 `siteId` 필터 (Prisma extension으로 강제)
- `/admin`은 별도 호스트(예: `admin.cookiepress.local`)에 두고 사용자가 사이트 전환
- 테마/도메인/사용자 권한 모두 사이트 단위

---

## 리비전 히스토리

- 발행 시: 새 `Revision` 행 생성 (`content = published`)
- 자동 저장(draft) 시: 마지막 자동저장 리비전이 5분 내면 덮어쓰기, 아니면 새 행
- 관리 UI: 페이지별 타임라인 → 클릭 시 좌(현재) / 우(과거) 두 캔버스 시각 비교 + "이 버전 복원" 버튼
- 복원 = 해당 `content`를 새 `draft`로 복사 (히스토리 보존)

---

## 디렉토리 구조

```
cookiepress/
├── apps/
│   ├── web/                # Next.js (view + edit 모드 통합)
│   │   ├── app/
│   │   │   ├── (site)/[[...path]]/page.tsx     # 동적 페이지/포스트 라우팅
│   │   │   ├── (admin)/admin/...               # 관리 화면
│   │   │   └── api/
│   │   ├── lib/blocks/                          # BlockRegistry + 각 블록 view/edit
│   │   ├── lib/editor/                          # TipTap 통합
│   │   ├── components/admin-bar/
│   │   └── middleware.ts                        # 멀티사이트 라우팅
│   └── worker/             # 미디어 변환, 예약 발행(후일)
├── packages/
│   ├── db/                 # Prisma 스키마 + 클라이언트
│   ├── blocks-core/        # 블록 스키마/렌더러 (양 모드 공유)
│   └── ui/                 # 공통 디자인 시스템 (Tailwind + tokens)
├── docker/
│   ├── docker-compose.yml  # web + postgres + minio + caddy + redis
│   └── Caddyfile
└── prisma/migrations/
```

---

## MVP 구현 순서 (실행 가능한 단계)

1. **인프라**: pnpm workspace, Next.js 15, Tailwind, Prisma + Postgres, Docker Compose (db/minio/redis), Caddyfile 골격
2. **인증/멀티사이트**: Auth.js, Site/Domain/Membership 모델, middleware 호스트 라우팅, `/admin` 로그인
3. **콘텐츠 모델**: Page/Post/Revision/Media 스키마, 시드 데이터 (1 사이트, 1 페이지)
4. **BlockRegistry + view 렌더러**: paragraph/heading/image/quote/spacer/divider 6개 블록, RSC로 published JSON → HTML
5. **TipTap 통합**: 같은 6 블록의 NodeView, EditableCanvas, `?edit=1` 진입
6. **Admin overlay**: 호버 핸들(+, 삭제, 이동), 사이드 패널(블록 속성 편집), 슬래시 명령("/")으로 블록 삽입
7. **저장 파이프라인**: 디바운스 PATCH, 옵티미스틱, 발행 버튼, `revalidateTag`
8. **미디어**: MinIO 업로드 API, 이미지 블록에서 드래그·드롭/리플레이스, sharp 변환
9. **리비전 히스토리**: 자동/발행 시점 스냅샷, 타임라인 UI, 복원
10. **페이지 빌더 블록**: hero, columns(2/3), section, cta, embed — 자유 레이아웃을 위한 컨테이너 블록
11. **블로그 기본**: Post 목록/단일 페이지, 카테고리/태그, 작성자, 표지 이미지
12. **테마 시스템**: 사이트별 색/폰트 토큰 → CSS 변수 → 블록 컴포넌트가 토큰 참조
13. **VM 배포**: Docker Compose, Caddy 자동 HTTPS, 백업 스크립트(pg_dump + mc mirror)

각 단계마다 동작 검증 (다음 섹션).

---

## 비-MVP / 후일 (스키마는 미리 대비)

- i18n 다국어: `Page`/`Post`에 `localeRoot` + `locale` 필드 추가, 라우팅 prefix
- 실시간 협업: TipTap collaboration + Yjs + y-websocket worker
- 예약 발행: Redis 큐 + cron worker
- 댓글, 폼, 검색(Meilisearch), 분석, 플러그인 SDK
- 블록 마켓플레이스(외부 블록 동적 로드)

---

## 검증 (verification)

각 단계 끝마다 다음을 수동으로 통과해야 한다.

**개발 환경 띄우기**
```bash
docker compose -f docker/docker-compose.yml up -d   # postgres, minio, redis
pnpm -F web prisma migrate dev
pnpm -F web dev
```

**MVP 끝났을 때 사람-검증 체크리스트** (Claude in Chrome으로 자동 시연 가능):
1. `admin.local`에서 로그인 → 사이트 목록 → 페이지 진입
2. 페이지 위에서 `?edit=1` → 인라인 편집 모드 진입, admin bar 표시 확인
3. 본문 클릭해 타이핑 → 즉시 화면에 반영, 0.7s 후 네트워크 탭에 PATCH 1회
4. `/` 입력 → 블록 메뉴 → 이미지 블록 → 드래그·드롭 업로드 → 즉시 렌더
5. 호버 → 블록 이동/삭제, 슬래시로 hero/columns 등 페이지 빌더 블록 추가
6. "발행" 클릭 → 새 탭에서 같은 URL을 비로그인 상태로 열어 새 내용 확인 (캐시 무효화 동작)
7. 리비전 메뉴 → 이전 버전과 시각 비교 → 복원 → draft 갱신 확인
8. 두 번째 도메인을 `Site B`로 매핑 → 같은 admin에서 사이트 전환, 두 사이트 콘텐츠가 격리되는지 확인
9. VM에 `docker compose up -d` → 도메인 연결 → HTTPS 자동 발급(Caddy) → 위 흐름 동일 동작

**자동 검증**
- Prisma 스키마 단위 테스트 (사이트 간 격리, 권한)
- 블록 트리 직렬화/역직렬화 라운드트립 테스트
- Playwright e2e: 위 체크리스트 1·3·6·7번을 시나리오로 자동화

---

## 주요 위험과 대응

| 위험 | 대응 |
|---|---|
| TipTap NodeView 안에서 페이지 빌더의 복잡한 컨테이너(columns 등)를 다루기 어려움 | 컨테이너는 TipTap **밖**에서 관리(블록 트리 상위), 텍스트 블록만 TipTap doc으로. 즉 "여러 TipTap 인스턴스 + 외곽 블록 트리" 하이브리드 |
| view/edit 컴포넌트가 두 갈래로 갈리면서 동기화 깨짐 | 가능한 한 같은 컴포넌트 한 개에 `editable` prop만 분기. 진짜 다른 트리(편집 핸들 등)만 overlay로 분리 |
| 멀티사이트 격리 누락 → 데이터 유출 | Prisma extension으로 `siteId` 자동 주입 + 모든 API 핸들러 가드 + e2e 격리 테스트 |
| 셀프호스팅 백업/복구 | 일일 `pg_dump` + `mc mirror`(MinIO) 크론 스크립트를 처음부터 포함 |
| MVP 야심 비대 | 단계 1–9가 진짜 MVP, 10–13은 베타. 각 단계 끝마다 사용자와 합의하고 다음 진행 |
