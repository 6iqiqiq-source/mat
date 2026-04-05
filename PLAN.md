# MAT 개발 구현 계획

## 기술 스택

| 항목 | 기술 |
|---|---|
| 프레임워크 | Next.js 16.2.2 (App Router) |
| 런타임 | React 19 |
| 스타일링 | Tailwind CSS v4 |
| 백엔드/DB | Supabase (PostgreSQL + Auth) |
| 배포 | Vercel (Root Directory: `mat`) |

---

## 프로젝트 구조

```
mat/
├── app/
│   ├── layout.tsx                        # 루트 레이아웃
│   ├── page.tsx                          # 랜딩 페이지 (/)
│   ├── globals.css
│   │
│   ├── (auth)/                           # 인증 관련 Route Group (레이아웃 없음)
│   │   └── admin/
│   │       └── login/
│   │           └── page.tsx              # 어드민 로그인 (/admin/login)
│   │
│   └── (admin)/                          # 어드민 Route Group (사이드바/헤더 레이아웃)
│       ├── layout.tsx
│       └── admin/
│           ├── page.tsx                  # 대시보드 (/admin)
│           ├── leads/
│           │   └── page.tsx              # 문의 관리 (/admin/leads)
│           ├── content/
│           │   └── page.tsx              # 콘텐츠 편집 (/admin/content)
│           └── settings/
│               └── page.tsx              # 설정 (/admin/settings)
│
├── components/
│   ├── landing/                          # 랜딩 페이지 섹션 컴포넌트
│   │   ├── HeroSection.tsx
│   │   ├── FeaturesSection.tsx
│   │   ├── HowItWorksSection.tsx
│   │   ├── TestimonialsSection.tsx
│   │   ├── PricingSection.tsx
│   │   ├── FaqSection.tsx
│   │   ├── CtaSection.tsx
│   │   └── Footer.tsx
│   ├── admin/                            # 어드민 전용 컴포넌트
│   │   ├── Sidebar.tsx
│   │   ├── Header.tsx
│   │   ├── StatCard.tsx
│   │   └── DataTable.tsx
│   └── ui/                               # 공통 UI 컴포넌트
│       ├── Button.tsx
│       ├── Input.tsx
│       └── Badge.tsx
│
├── lib/
│   ├── supabase/
│   │   ├── client.ts                     # 브라우저/서버 클라이언트 팩토리
│   │   └── types.ts                      # DB 타입 정의
│   └── actions/
│       ├── auth.ts                       # 로그인/로그아웃 Server Action
│       ├── leads.ts                      # 문의 저장/수정 Server Action
│       └── content.ts                    # 콘텐츠 수정 Server Action
│
├── middleware.ts                          # 어드민 라우트 인증 가드
├── supabase/
│   └── migrations/
│       ├── 001_create_user_roles.sql
│       ├── 002_create_site_content.sql
│       └── 003_create_leads.sql
├── .env.local
└── PLAN.md
```

---

## 랜딩 페이지 구성 (`/`)

| 섹션 | 내용 | 비고 |
|---|---|---|
| Hero | 메인 헤드라인 + CTA 버튼 | 첫인상, 전환율 핵심 |
| Features | 핵심 기능 카드 3~4개 | 아이콘 + 제목 + 설명 |
| How It Works | 단계별 사용 흐름 | 번호 스텝 형태 |
| Testimonials | 고객 후기 | 아바타 + 이름 + 리뷰 |
| Pricing | 요금제 | Free / Pro 카드 |
| FAQ | 자주 묻는 질문 | Accordion 형태 |
| CTA | 문의 폼 | `leads` 테이블에 INSERT |
| Footer | 링크, 저작권 | SNS, 약관 |

- 모든 텍스트 콘텐츠는 `site_content` 테이블에서 가져옴 (재배포 없이 수정 가능)

---

## 어드민 페이지 구성 (`/admin/*`)

| 경로 | 기능 |
|---|---|
| `/admin` | 대시보드 — 문의 수 통계, 최근 활동 |
| `/admin/leads` | 문의 목록 + 상태 변경 (신규/검토중/완료) + 삭제 |
| `/admin/content` | 랜딩 페이지 섹션별 텍스트 편집 |
| `/admin/settings` | 사이트 이름, 메타 정보, SNS 링크 |

---

## Supabase 테이블 설계

### `user_roles` — 어드민 역할 관리

```sql
CREATE TABLE user_roles (
  id         uuid PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  role       text NOT NULL CHECK (role IN ('admin', 'viewer')),
  created_at timestamptz DEFAULT now()
);
```

### `leads` — 방문자 문의

```sql
CREATE TABLE leads (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  name       text NOT NULL,
  email      text NOT NULL,
  phone      text,
  message    text,
  status     text DEFAULT 'new' CHECK (status IN ('new', 'reviewing', 'done')),
  created_at timestamptz DEFAULT now(),
  updated_at timestamptz DEFAULT now()
);
```

### `site_content` — 랜딩 페이지 CMS

```sql
CREATE TABLE site_content (
  id         uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  section    text NOT NULL,   -- 'hero', 'features', 'pricing' 등
  key        text NOT NULL,   -- 'title', 'subtitle', 'cta_text' 등
  value      text NOT NULL,
  updated_at timestamptz DEFAULT now(),
  UNIQUE (section, key)
);
```

### RLS 정책 요약

| 테이블 | 공개 SELECT | 공개 INSERT | 어드민 ALL |
|---|---|---|---|
| `user_roles` | 불가 | 불가 | 가능 |
| `leads` | 불가 | 가능 (문의 폼) | 가능 |
| `site_content` | 가능 | 불가 | 가능 |

- `is_admin()` SECURITY DEFINER 함수를 별도로 만들어 RLS 무한 재귀 방지

---

## 인증 전략

### 흐름

```
사용자 → /admin 접근
  ↓
middleware.ts — Supabase 세션 쿠키 검증
  → 세션 없음: /admin/login 리다이렉트
  → 세션 있음: user_roles에서 role = 'admin' 확인
        → 없음: /admin/login?error=unauthorized
        → 있음: 통과
```

### Next.js 16 middleware 파일명

- `middleware.ts` (프로젝트 루트)
- `export default async function middleware(req: NextRequest)` 형태
- `export const config = { matcher: ['/admin/:path*'] }`

### 어드민 계정 생성

- Supabase 대시보드에서 직접 생성 (가입 폼 불필요)
- 생성 후 `user_roles` 테이블에 수동으로 `role = 'admin'` 레코드 삽입

---

## 환경 변수

```bash
# .env.local
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_DEFAULT_KEY=
SUPABASE_SERVICE_ROLE_KEY=          # 서버 전용, NEXT_PUBLIC 붙이지 말 것
NEXT_PUBLIC_SITE_URL=               # 배포 후 Vercel 도메인
```

---

## Vercel 배포 설정

- **Root Directory**: `mat`
- **Framework Preset**: Next.js (자동 감지)
- **Node.js**: 20.x 이상
- 환경 변수 4개 등록 (위 참고)
- Supabase 대시보드 → Authentication → URL Configuration에 Vercel 도메인 추가

---

## 구현 단계

### Phase 1 — Supabase 클라이언트 설정
- [ ] `lib/supabase/client.ts` — 브라우저/서버 클라이언트 팩토리 작성
- [ ] `lib/supabase/types.ts` — DB 타입 정의

### Phase 2 — DB 스키마 구축
- [ ] `supabase/migrations/001_create_user_roles.sql`
- [ ] `supabase/migrations/002_create_site_content.sql` + 초기 시드 데이터
- [ ] `supabase/migrations/003_create_leads.sql`
- [ ] Supabase 대시보드에서 마이그레이션 실행

### Phase 3 — 인증 레이어
- [ ] `middleware.ts` — `/admin/*` 세션 검증 + role 체크
- [ ] `app/(auth)/admin/login/page.tsx` — 로그인 폼
- [ ] `lib/actions/auth.ts` — 로그인/로그아웃 Server Action

### Phase 4 — 어드민 페이지
- [ ] `app/(admin)/layout.tsx` — Sidebar + Header
- [ ] `/admin` 대시보드
- [ ] `/admin/leads` 문의 관리
- [ ] `/admin/content` 콘텐츠 편집
- [ ] `/admin/settings` 설정

### Phase 5 — 랜딩 페이지
- [ ] `site_content` 데이터 fetch (Server Component)
- [ ] 섹션 컴포넌트 순서대로 구현
- [ ] 문의 폼 → `lib/actions/leads.ts` 연결
- [ ] 반응형 레이아웃 검증

### Phase 6 — 배포
- [ ] `next build` 에러 0 확인
- [ ] Vercel 프로젝트 생성, Root Directory `mat` 지정
- [ ] 환경 변수 등록
- [ ] Supabase Redirect URL 추가
- [ ] 프로덕션 로그인 플로우 검증
