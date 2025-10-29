# 구글 캘린더 AI 에이전트 서비스 계약서

## 문서 정보
- **프로젝트명**: Google Calendar AI Agent Application
- **버전**: 1.0.0
- **작성일**: 2025-10-29
- **계약 ID**: 9665eba6-4312-4367-bd7e-28453f18c5f3

---

## 1. 서비스 개요

### 1.1 서비스 명칭
**구글 캘린더 AI 에이전트 (Google Calendar AI Agent)**

### 1.2 서비스 설명
사용자가 자연어로 일정을 입력하면 AI가 이를 해석하여 자동으로 구글 캘린더에 이벤트를 생성하는 지능형 일정 관리 어플리케이션입니다.

### 1.3 비즈니스 목표
- 일정 등록 시간을 90% 단축
- 자연어 처리를 통한 직관적인 사용자 경험 제공
- 구글 캘린더와의 원활한 통합
- 반복적인 일정 관리 작업 자동화

### 1.4 타겟 사용자
- 바쁜 일정을 관리하는 비즈니스 전문가
- 다수의 미팅과 이벤트를 조율하는 관리자
- 효율적인 시간 관리를 원하는 개인 사용자
- 구글 캘린더를 주요 일정 관리 도구로 사용하는 모든 사용자

### 1.5 핵심 기능
- 자연어 기반 일정 입력 (예: "내일 오후 3시에 김대리와 회의")
- AI 기반 날짜/시간/참석자 자동 추출
- 구글 캘린더 API 연동을 통한 실시간 이벤트 생성
- 일정 이력 및 관리 대시보드
- 다국어 지원 (한국어, 영어)
- 반복 일정 지원
- 참석자 자동 초대

---

## 2. 시스템 아키텍처

### 2.1 전체 아키텍처 개요

```mermaid
graph TB
    subgraph "클라이언트 계층"
        A[React 웹 애플리케이션]
    end
    
    subgraph "API 게이트웨이"
        B[FastAPI 백엔드]
    end
    
    subgraph "비즈니스 로직"
        C[AI 에이전트<br/>LangChain]
        D[일정 관리 서비스]
        E[사용자 관리 서비스]
    end
    
    subgraph "외부 서비스"
        F[Google Calendar API]
        G[OpenAI API]
    end
    
    subgraph "데이터 계층"
        H[(PostgreSQL)]
        I[(Redis Cache)]
    end
    
    A -->|HTTP/REST| B
    B --> C
    B --> D
    B --> E
    C -->|LLM 요청| G
    D -->|캘린더 연동| F
    D --> H
    E --> H
    B --> I
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#f0e1ff
    style H fill:#e1ffe1
    style I fill:#ffe1e1
```

### 2.2 컴포넌트 분류

#### 프론트엔드
- **프레임워크**: React 18.2+
- **상태 관리**: Redux Toolkit
- **UI 라이브러리**: Material-UI (MUI) v5
- **HTTP 클라이언트**: Axios
- **라우팅**: React Router v6

#### 백엔드
- **프레임워크**: FastAPI 0.104+
- **언어**: Python 3.11+
- **ORM**: SQLAlchemy 2.0
- **인증**: OAuth 2.0 + JWT
- **데이터베이스**: PostgreSQL 15+
- **캐싱**: Redis 7+
- **태스크 큐**: Celery + Redis

#### AI 에이전트
- **프레임워크**: LangChain 0.1+
- **LLM**: OpenAI GPT-4
- **NLP 라이브러리**: spaCy, python-dateutil
- **프롬프트 엔지니어링**: Few-shot learning

### 2.3 기술 스택 요약

| 계층 | 기술 | 버전 | 목적 |
|------|------|------|------|
| Frontend | React | 18.2+ | UI 프레임워크 |
| Frontend | Redux Toolkit | 2.0+ | 상태 관리 |
| Frontend | Material-UI | 5.14+ | UI 컴포넌트 |
| Backend | FastAPI | 0.104+ | API 서버 |
| Backend | Python | 3.11+ | 백엔드 언어 |
| Backend | SQLAlchemy | 2.0+ | ORM |
| Database | PostgreSQL | 15+ | 주 데이터베이스 |
| Cache | Redis | 7+ | 캐싱 및 세션 |
| AI | LangChain | 0.1+ | 에이전트 프레임워크 |
| AI | OpenAI | 1.0+ | LLM API |
| Queue | Celery | 5.3+ | 비동기 작업 처리 |
| Deployment | Docker | 24+ | 컨테이너화 |
| Orchestration | Docker Compose | 2.0+ | 로컬 개발 |

### 2.4 데이터 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as Frontend
    participant B as Backend API
    participant A as AI Agent
    participant L as LLM (GPT-4)
    participant G as Google Calendar
    participant D as Database
    
    U->>F: "내일 오후 3시에 김대리와 회의"
    F->>B: POST /api/v1/events/parse
    B->>A: 자연어 파싱 요청
    A->>L: 프롬프트 전송
    L->>A: 구조화된 데이터 반환
    A->>B: {title, date, time, attendees}
    B->>D: 일정 정보 저장
    B->>G: 캘린더 이벤트 생성
    G->>B: 이벤트 ID 반환
    B->>D: 구글 이벤트 ID 업데이트
    B->>F: 성공 응답
    F->>U: 생성된 일정 표시
```

---

## 3. 프론트엔드 사양

### 3.1 UI/UX 요구사항

#### 주요 원칙
- **간결성**: 최소한의 입력으로 최대 효과
- **즉각성**: 실시간 피드백 제공
- **명확성**: 파싱 결과를 명확히 표시
- **반응성**: 모바일 및 데스크톱 최적화

#### 디자인 가이드
- Material Design 3 원칙 준수
- 다크 모드 지원
- 접근성 표준 (WCAG 2.1 AA) 준수
- 반응형 디자인 (모바일 우선)

### 3.2 페이지 구조

| 라우트 | 페이지명 | 설명 | 권한 |
|--------|---------|------|------|
| `/` | 홈/대시보드 | 일정 입력 및 최근 일정 표시 | 인증 필요 |
| `/login` | 로그인 | 구글 OAuth 로그인 | 공개 |
| `/dashboard` | 대시보드 | 모든 일정 관리 | 인증 필요 |
| `/calendar` | 캘린더 뷰 | 월/주/일 캘린더 뷰 | 인증 필요 |
| `/history` | 이력 조회 | 생성된 일정 이력 | 인증 필요 |
| `/settings` | 설정 | 사용자 설정 및 연동 관리 | 인증 필요 |

### 3.3 컴포넌트 계층 구조

```
App
├── AuthProvider (인증 컨텍스트)
├── ThemeProvider (테마 관리)
├── Router
│   ├── PublicLayout
│   │   └── LoginPage
│   │       ├── GoogleLoginButton
│   │       └── Logo
│   └── PrivateLayout (인증 필요)
│       ├── Header
│       │   ├── UserMenu
│       │   └── NotificationBell
│       ├── Sidebar
│       │   └── Navigation
│       └── MainContent
│           ├── DashboardPage
│           │   ├── EventInputForm
│           │   │   ├── NaturalLanguageInput
│           │   │   ├── ParsedEventPreview
│           │   │   └── SubmitButton
│           │   ├── RecentEvents
│           │   └── QuickStats
│           ├── CalendarPage
│           │   ├── CalendarView (MUI DateCalendar)
│           │   └── EventList
│           ├── HistoryPage
│           │   ├── EventTable
│           │   └── FilterBar
│           └── SettingsPage
│               ├── ProfileSettings
│               ├── CalendarIntegration
│               └── NotificationSettings
```

### 3.4 상태 관리

#### Redux Store 구조

```typescript
interface RootState {
  auth: {
    user: User | null;
    isAuthenticated: boolean;
    accessToken: string | null;
    loading: boolean;
  };
  events: {
    list: Event[];
    current: Event | null;
    loading: boolean;
    error: string | null;
  };
  calendar: {
    selectedDate: Date;
    view: 'month' | 'week' | 'day';
    events: CalendarEvent[];
  };
  ui: {
    theme: 'light' | 'dark';
    sidebarOpen: boolean;
    notifications: Notification[];
  };
}
```

### 3.5 API 연동 패턴

```typescript
// API 클라이언트 설정
import axios from 'axios';

const apiClient = axios.create({
  baseURL: process.env.REACT_APP_API_URL || 'http://localhost:8000',
  timeout: 10000,
});

// 요청 인터셉터 - 토큰 자동 추가
apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem('accessToken');
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// 응답 인터셉터 - 에러 처리
apiClient.interceptors.response.use(
  (response) => response,
  (error) => {
    if (error.response?.status === 401) {
      // 토큰 만료 처리
      store.dispatch(logout());
    }
    return Promise.reject(error);
  }
);
```

### 3.6 핵심 기능 구현

#### 자연어 입력 컴포넌트

```typescript
interface NaturalLanguageInputProps {
  onSubmit: (text: string) => void;
  loading: boolean;
}

const NaturalLanguageInput: React.FC<NaturalLanguageInputProps> = ({ 
  onSubmit, 
  loading 
}) => {
  const [text, setText] = useState('');
  const [examples] = useState([
    "내일 오후 3시에 김대리와 회의",
    "다음 주 월요일 10시 프로젝트 리뷰",
    "매주 금요일 5시 팀 회식"
  ]);

  const handleSubmit = () => {
    if (text.trim()) {
      onSubmit(text);
      setText('');
    }
  };

  return (
    <Box>
      <TextField
        fullWidth
        multiline
        rows={3}
        placeholder="일정을 자연어로 입력하세요..."
        value={text}
        onChange={(e) => setText(e.target.value)}
        disabled={loading}
      />
      <Box mt={2}>
        <Typography variant="caption" color="textSecondary">
          예시:
        </Typography>
        <Stack direction="row" spacing={1} mt={1}>
          {examples.map((example, idx) => (
            <Chip
              key={idx}
              label={example}
              onClick={() => setText(example)}
              size="small"
            />
          ))}
        </Stack>
      </Box>
      <Button
        variant="contained"
        onClick={handleSubmit}
        disabled={!text.trim() || loading}
        startIcon={loading ? <CircularProgress size={20} /> : <SendIcon />}
      >
        일정 생성
      </Button>
    </Box>
  );
};
```

---

## 4. 백엔드 사양

### 4.1 API 프레임워크 구조

```
backend/
├── app/
│   ├── main.py                 # FastAPI 애플리케이션 진입점
│   ├── config.py               # 설정 관리
│   ├── dependencies.py         # 의존성 주입
│   ├── api/
│   │   ├── v1/
│   │   │   ├── router.py       # API 라우터 통합
│   │   │   ├── auth.py         # 인증 엔드포인트
│   │   │   ├── events.py       # 일정 엔드포인트
│   │   │   ├── calendar.py     # 캘린더 엔드포인트
│   │   │   └── users.py        # 사용자 엔드포인트
│   ├── models/
│   │   ├── user.py
│   │   ├── event.py
│   │   └── calendar_sync.py
│   ├── schemas/
│   │   ├── user.py
│   │   ├── event.py
│   │   └── calendar.py
│   ├── services/
│   │   ├── ai_agent.py         # AI 에이전트 서비스
│   │   ├── calendar_service.py # 구글 캘린더 연동
│   │   ├── event_service.py    # 일정 관리 로직
│   │   └── auth_service.py     # 인증 서비스
│   ├── core/
│   │   ├── security.py         # 보안 유틸리티
│   │   ├── cache.py            # Redis 캐싱
│   │   └── database.py         # DB 연결
│   └── tasks/
│       └── celery_tasks.py     # 백그라운드 작업
├── tests/
├── alembic/                    # DB 마이그레이션
├── requirements.txt
└── Dockerfile
```

### 4.2 데이터베이스 스키마

#### ERD (Entity Relationship Diagram)

```mermaid
erDiagram
    USERS ||--o{ EVENTS : creates
    USERS ||--|| GOOGLE_AUTH : has
    USERS ||--o{ CALENDAR_SYNCS : has
    EVENTS ||--o{ EVENT_ATTENDEES : has
    
    USERS {
        uuid id PK
        string email UK
        string name
        string profile_image_url
        timestamp created_at
        timestamp updated_at
    }
    
    GOOGLE_AUTH {
        uuid id PK
        uuid user_id FK
        string access_token
        string refresh_token
        timestamp token_expires_at
        string calendar_id
        timestamp created_at
        timestamp updated_at
    }
    
    EVENTS {
        uuid id PK
        uuid user_id FK
        string title
        text description
        string natural_language_input
        timestamp start_time
        timestamp end_time
        string timezone
        string location
        boolean is_all_day
        string recurrence_rule
        string google_event_id UK
        string status
        json ai_parsed_data
        timestamp created_at
        timestamp updated_at
    }
    
    EVENT_ATTENDEES {
        uuid id PK
        uuid event_id FK
        string email
        string name
        string response_status
        timestamp created_at
    }
    
    CALENDAR_SYNCS {
        uuid id PK
        uuid user_id FK
        string sync_token
        timestamp last_sync_at
        string status
        json error_log
        timestamp created_at
    }
```

### 4.3 인증 및 권한 관리

#### OAuth 2.0 흐름

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as Frontend
    participant B as Backend
    participant G as Google OAuth
    
    U->>F: "구글로 로그인" 클릭
    F->>B: GET /api/v1/auth/google/authorize
    B->>F: Redirect URL 반환
    F->>G: 구글 로그인 페이지로 리다이렉트
    U->>G: 로그인 및 권한 승인
    G->>F: Authorization Code 반환
    F->>B: POST /api/v1/auth/google/callback (code)
    B->>G: Access Token 요청
    G->>B: Access Token 반환
    B->>B: 사용자 정보 조회 및 DB 저장
    B->>F: JWT Token 반환
    F->>F: localStorage에 토큰 저장
    F->>U: 대시보드로 리다이렉트
```

#### JWT 토큰 구조

```python
# JWT Payload
{
    "sub": "user_id",  # Subject (사용자 ID)
    "email": "user@example.com",
    "exp": 1698765432,  # Expiration time
    "iat": 1698679032,  # Issued at
    "scopes": ["calendar.events", "user.profile"]
}
```

### 4.4 비즈니스 로직

#### 일정 생성 프로세스

```python
from fastapi import Depends, HTTPException
from sqlalchemy.orm import Session
from app.services.ai_agent import AIAgentService
from app.services.calendar_service import GoogleCalendarService
from app.models.event import Event
from app.schemas.event import EventCreate, EventResponse

async def create_event_from_natural_language(
    natural_input: str,
    user_id: str,
    db: Session = Depends(get_db),
    ai_agent: AIAgentService = Depends(),
    calendar_service: GoogleCalendarService = Depends()
) -> EventResponse:
    """
    자연어 입력으로부터 구글 캘린더 이벤트 생성
    
    프로세스:
    1. AI 에이전트로 자연어 파싱
    2. 파싱된 데이터 검증
    3. 데이터베이스에 이벤트 저장
    4. 구글 캘린더 API 호출
    5. 구글 이벤트 ID 업데이트
    """
    
    # 1. AI 파싱
    try:
        parsed_data = await ai_agent.parse_event(natural_input)
    except Exception as e:
        raise HTTPException(
            status_code=422,
            detail=f"일정 파싱 실패: {str(e)}"
        )
    
    # 2. 데이터 검증
    if not parsed_data.get('title') or not parsed_data.get('start_time'):
        raise HTTPException(
            status_code=400,
            detail="제목과 시작 시간은 필수입니다"
        )
    
    # 3. DB 저장
    event = Event(
        user_id=user_id,
        title=parsed_data['title'],
        description=parsed_data.get('description'),
        natural_language_input=natural_input,
        start_time=parsed_data['start_time'],
        end_time=parsed_data.get('end_time'),
        location=parsed_data.get('location'),
        timezone=parsed_data.get('timezone', 'Asia/Seoul'),
        ai_parsed_data=parsed_data,
        status='pending'
    )
    db.add(event)
    db.commit()
    db.refresh(event)
    
    # 4. 구글 캘린더 동기화 (비동기 태스크)
    try:
        google_event = await calendar_service.create_event(
            user_id=user_id,
            event_data={
                'summary': event.title,
                'description': event.description,
                'start': {
                    'dateTime': event.start_time.isoformat(),
                    'timeZone': event.timezone
                },
                'end': {
                    'dateTime': event.end_time.isoformat(),
                    'timeZone': event.timezone
                },
                'location': event.location,
                'attendees': [
                    {'email': att} for att in parsed_data.get('attendees', [])
                ]
            }
        )
        
        # 5. 구글 이벤트 ID 업데이트
        event.google_event_id = google_event['id']
        event.status = 'synced'
        db.commit()
        
    except Exception as e:
        event.status = 'failed'
        db.commit()
        raise HTTPException(
            status_code=500,
            detail=f"구글 캘린더 동기화 실패: {str(e)}"
        )
    
    return EventResponse.from_orm(event)
```

### 4.5 캐싱 전략

#### Redis 캐싱 패턴

```python
from redis import Redis
from typing import Optional
import json

class CacheService:
    def __init__(self, redis_client: Redis):
        self.redis = redis_client
    
    def get_user_events(self, user_id: str) -> Optional[list]:
        """사용자 일정 목록 캐시 조회"""
        key = f"user:{user_id}:events"
        cached = self.redis.get(key)
        if cached:
            return json.loads(cached)
        return None
    
    def set_user_events(self, user_id: str, events: list, ttl: int = 300):
        """사용자 일정 목록 캐싱 (TTL: 5분)"""
        key = f"user:{user_id}:events"
        self.redis.setex(key, ttl, json.dumps(events))
    
    def invalidate_user_cache(self, user_id: str):
        """사용자 캐시 무효화"""
        pattern = f"user:{user_id}:*"
        for key in self.redis.scan_iter(pattern):
            self.redis.delete(key)
```

#### 캐싱 정책

| 데이터 유형 | TTL | 무효화 조건 |
|------------|-----|-----------|
| 사용자 프로필 | 1시간 | 프로필 업데이트 시 |
| 일정 목록 | 5분 | 일정 생성/수정/삭제 시 |
| 구글 토큰 | 50분 | 토큰 갱신 시 |
| AI 파싱 결과 | 1시간 | 동일 입력에 대한 캐시 |

### 4.6 백그라운드 작업

#### Celery 태스크 정의

```python
from celery import Celery
from app.services.calendar_service import GoogleCalendarService

celery_app = Celery('calendar_agent', broker='redis://localhost:6379/0')

@celery_app.task(bind=True, max_retries=3)
def sync_calendar_events(self, user_id: str):
    """
    구글 캘린더 이벤트 동기화
    - 주기적 실행 (1시간마다)
    - 실패 시 재시도 (최대 3회)
    """
    try:
        service = GoogleCalendarService()
        service.sync_user_events(user_id)
    except Exception as exc:
        # 재시도 (지수 백오프)
        raise self.retry(exc=exc, countdown=60 * (2 ** self.request.retries))

@celery_app.task
def send_event_reminder(event_id: str):
    """일정 리마인더 전송"""
    # 구현 생략
    pass

# 스케줄링 설정
celery_app.conf.beat_schedule = {
    'sync-all-calendars': {
        'task': 'app.tasks.sync_calendar_events',
        'schedule': 3600.0,  # 1시간
    },
}
```

---

## 5. AI 에이전트 사양

### 5.1 에이전트 아키텍처

```mermaid
graph LR
    A[자연어 입력] --> B[전처리]
    B --> C[LangChain Agent]
    C --> D[LLM GPT-4]
    D --> E[후처리]
    E --> F[구조화된 데이터]
    
    C --> G[도구: 날짜 파싱]
    C --> H[도구: 이메일 추출]
    C --> I[도구: 장소 인식]
    
    style D fill:#f9f,stroke:#333,stroke-width:2px
```

### 5.2 에이전트 기능

#### 핵심 역량
1. **날짜/시간 추출**: "내일", "다음 주 월요일", "3일 후" 등 상대적 표현 이해
2. **제목 생성**: 자연어로부터 간결한 일정 제목 생성
3. **참석자 인식**: 이름, 이메일 주소 추출
4. **장소 추출**: 주소, 장소명 인식
5. **반복 패턴 인식**: "매주", "격주", "매월" 등 반복 규칙 파악
6. **다국어 지원**: 한국어, 영어 자연어 처리

### 5.3 프롬프트 엔지니어링

#### 시스템 프롬프트

```python
SYSTEM_PROMPT = """
당신은 일정 관리 전문 AI 어시스턴트입니다.
사용자의 자연어 입력을 분석하여 구글 캘린더 이벤트를 생성하는 데 필요한 구조화된 데이터를 추출합니다.

입력 예시:
- "내일 오후 3시에 김대리와 회의"
- "다음 주 월요일 10시부터 12시까지 프로젝트 리뷰 미팅, 장소는 3층 회의실"
- "매주 금요일 5시 팀 회식"

출력 형식 (JSON):
{
    "title": "간결한 일정 제목",
    "description": "상세 설명 (선택사항)",
    "start_time": "ISO 8601 형식 (YYYY-MM-DDTHH:MM:SS)",
    "end_time": "ISO 8601 형식 (YYYY-MM-DDTHH:MM:SS)",
    "attendees": ["email1@example.com", "이름"],
    "location": "장소명 또는 주소",
    "timezone": "Asia/Seoul",
    "recurrence": "RRULE 형식 (반복 일정인 경우)"
}

규칙:
1. 현재 날짜/시간을 기준으로 상대적 표현을 절대 시간으로 변환
2. 종료 시간이 명시되지 않은 경우 시작 시간 + 1시간으로 설정
3. 참석자 정보가 있으면 이메일 또는 이름으로 추출
4. 불명확한 정보는 null로 반환
5. 한국어 입력의 경우 timezone은 "Asia/Seoul"로 기본 설정

현재 날짜/시간: {current_datetime}
"""
```

#### Few-shot Examples

```python
FEW_SHOT_EXAMPLES = [
    {
        "input": "내일 오후 3시에 김대리와 회의",
        "output": {
            "title": "김대리와 회의",
            "description": None,
            "start_time": "2025-10-30T15:00:00",
            "end_time": "2025-10-30T16:00:00",
            "attendees": ["김대리"],
            "location": None,
            "timezone": "Asia/Seoul",
            "recurrence": None
        }
    },
    {
        "input": "다음 주 월요일 10시부터 12시까지 프로젝트 리뷰 미팅, 3층 회의실",
        "output": {
            "title": "프로젝트 리뷰 미팅",
            "description": None,
            "start_time": "2025-11-04T10:00:00",
            "end_time": "2025-11-04T12:00:00",
            "attendees": [],
            "location": "3층 회의실",
            "timezone": "Asia/Seoul",
            "recurrence": None
        }
    },
    {
        "input": "매주 금요일 오후 5시 팀 회식",
        "output": {
            "title": "팀 회식",
            "description": None,
            "start_time": "2025-10-31T17:00:00",
            "end_time": "2025-10-31T19:00:00",
            "attendees": [],
            "location": None,
            "timezone": "Asia/Seoul",
            "recurrence": "RRULE:FREQ=WEEKLY;BYDAY=FR"
        }
    }
]
```

### 5.4 LangChain 에이전트 구현

```python
from langchain.agents import Tool, AgentExecutor, LLMSingleActionAgent
from langchain.chat_models import ChatOpenAI
from langchain.prompts import StringPromptTemplate
from langchain.chains import LLMChain
from datetime import datetime, timedelta
import dateutil.parser
import pytz

class CalendarAgentService:
    def __init__(self, openai_api_key: str):
        self.llm = ChatOpenAI(
            model="gpt-4",
            temperature=0,
            openai_api_key=openai_api_key
        )
        self.tools = self._setup_tools()
        self.agent = self._create_agent()
    
    def _setup_tools(self) -> list[Tool]:
        """에이전트 도구 설정"""
        return [
            Tool(
                name="parse_relative_date",
                func=self._parse_relative_date,
                description="상대적 날짜 표현을 절대 날짜로 변환 (예: '내일', '다음 주 월요일')"
            ),
            Tool(
                name="extract_time",
                func=self._extract_time,
                description="시간 표현 추출 (예: '오후 3시', '15:00')"
            ),
            Tool(
                name="generate_rrule",
                func=self._generate_rrule,
                description="반복 패턴을 RRULE 형식으로 변환"
            )
        ]
    
    def _parse_relative_date(self, date_str: str) -> str:
        """상대적 날짜 파싱"""
        now = datetime.now(pytz.timezone('Asia/Seoul'))
        
        date_mappings = {
            '오늘': now,
            '내일': now + timedelta(days=1),
            '모레': now + timedelta(days=2),
            '다음 주': now + timedelta(weeks=1),
        }
        
        weekday_mappings = {
            '월요일': 0, '화요일': 1, '수요일': 2,
            '목요일': 3, '금요일': 4, '토요일': 5, '일요일': 6
        }
        
        # 구현 로직...
        return now.isoformat()
    
    def _extract_time(self, time_str: str) -> str:
        """시간 추출 및 정규화"""
        # 구현 로직...
        pass
    
    def _generate_rrule(self, recurrence_pattern: str) -> str:
        """반복 규칙 생성"""
        patterns = {
            '매일': 'RRULE:FREQ=DAILY',
            '매주': 'RRULE:FREQ=WEEKLY',
            '격주': 'RRULE:FREQ=WEEKLY;INTERVAL=2',
            '매월': 'RRULE:FREQ=MONTHLY',
        }
        return patterns.get(recurrence_pattern, '')
    
    async def parse_event(self, natural_input: str) -> dict:
        """
        자연어 입력을 구조화된 이벤트 데이터로 변환
        """
        prompt = self._build_prompt(natural_input)
        
        # LLM 호출
        response = await self.llm.apredict(prompt)
        
        # JSON 파싱
        import json
        try:
            parsed_data = json.loads(response)
            return self._validate_and_enrich(parsed_data)
        except json.JSONDecodeError as e:
            raise ValueError(f"LLM 응답 파싱 실패: {e}")
    
    def _build_prompt(self, user_input: str) -> str:
        """프롬프트 구성"""
        current_datetime = datetime.now(pytz.timezone('Asia/Seoul')).isoformat()
        return SYSTEM_PROMPT.format(current_datetime=current_datetime) + f"\n\n사용자 입력: {user_input}"
    
    def _validate_and_enrich(self, data: dict) -> dict:
        """데이터 검증 및 보완"""
        # 필수 필드 확인
        if not data.get('title'):
            raise ValueError("일정 제목이 필요합니다")
        
        if not data.get('start_time'):
            raise ValueError("시작 시간이 필요합니다")
        
        # 종료 시간 자동 설정
        if not data.get('end_time'):
            start = datetime.fromisoformat(data['start_time'])
            data['end_time'] = (start + timedelta(hours=1)).isoformat()
        
        # 기본 타임존 설정
        if not data.get('timezone'):
            data['timezone'] = 'Asia/Seoul'
        
        return data
```

### 5.5 에이전트 성능 최적화

#### 캐싱 전략
- 동일한 자연어 입력에 대한 파싱 결과 캐싱
- TTL: 1시간
- 캐시 키: `ai_parse:{hash(natural_input)}`

#### 에러 핸들링
```python
class AIParsingError(Exception):
    """AI 파싱 관련 에러"""
    pass

async def parse_with_retry(natural_input: str, max_retries: int = 2) -> dict:
    """재시도 로직이 포함된 파싱"""
    for attempt in range(max_retries + 1):
        try:
            return await agent.parse_event(natural_input)
        except Exception as e:
            if attempt == max_retries:
                raise AIParsingError(f"파싱 실패: {str(e)}")
            # 재시도 전 대기
            await asyncio.sleep(1)
```

---

## 6. 데이터 모델

### 6.1 SQLAlchemy 모델 정의

#### User 모델

```python
from sqlalchemy import Column, String, DateTime, Text
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.orm import relationship
import uuid
from datetime import datetime

class User(Base):
    __tablename__ = "users"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    email = Column(String(255), unique=True, nullable=False, index=True)
    name = Column(String(255), nullable=False)
    profile_image_url = Column(String(512), nullable=True)
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    google_auth = relationship("GoogleAuth", back_populates="user", uselist=False)
    events = relationship("Event", back_populates="user", cascade="all, delete-orphan")
    calendar_syncs = relationship("CalendarSync", back_populates="user")
    
    def __repr__(self):
        return f"<User(id={self.id}, email={self.email})>"
```

#### GoogleAuth 모델

```python
class GoogleAuth(Base):
    __tablename__ = "google_auth"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False, unique=True)
    access_token = Column(Text, nullable=False)
    refresh_token = Column(Text, nullable=False)
    token_expires_at = Column(DateTime, nullable=False)
    calendar_id = Column(String(255), default="primary")
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    user = relationship("User", back_populates="google_auth")
    
    @property
    def is_token_expired(self) -> bool:
        return datetime.utcnow() >= self.token_expires_at
```

#### Event 모델

```python
from sqlalchemy import Column, String, DateTime, Boolean, Text, Enum as SQLEnum
from sqlalchemy.dialects.postgresql import UUID, JSON
import enum

class EventStatus(str, enum.Enum):
    PENDING = "pending"
    SYNCED = "synced"
    FAILED = "failed"
    CANCELLED = "cancelled"

class Event(Base):
    __tablename__ = "events"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False, index=True)
    
    # 이벤트 정보
    title = Column(String(500), nullable=False)
    description = Column(Text, nullable=True)
    natural_language_input = Column(Text, nullable=False)
    
    # 시간 정보
    start_time = Column(DateTime, nullable=False, index=True)
    end_time = Column(DateTime, nullable=False)
    timezone = Column(String(50), default="Asia/Seoul")
    is_all_day = Column(Boolean, default=False)
    
    # 위치 및 반복
    location = Column(String(500), nullable=True)
    recurrence_rule = Column(String(500), nullable=True)  # RRULE 형식
    
    # 구글 연동
    google_event_id = Column(String(255), unique=True, nullable=True, index=True)
    status = Column(SQLEnum(EventStatus), default=EventStatus.PENDING, nullable=False)
    
    # AI 파싱 데이터 (디버깅용)
    ai_parsed_data = Column(JSON, nullable=True)
    
    # 타임스탬프
    created_at = Column(DateTime, default=datetime.utcnow)
    updated_at = Column(DateTime, default=datetime.utcnow, onupdate=datetime.utcnow)
    
    # Relationships
    user = relationship("User", back_populates="events")
    attendees = relationship("EventAttendee", back_populates="event", cascade="all, delete-orphan")
    
    def __repr__(self):
        return f"<Event(id={self.id}, title={self.title})>"
```

#### EventAttendee 모델

```python
class EventAttendee(Base):
    __tablename__ = "event_attendees"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    event_id = Column(UUID(as_uuid=True), ForeignKey("events.id"), nullable=False, index=True)
    email = Column(String(255), nullable=False)
    name = Column(String(255), nullable=True)
    response_status = Column(String(50), default="needsAction")  # needsAction, accepted, declined, tentative
    created_at = Column(DateTime, default=datetime.utcnow)
    
    # Relationships
    event = relationship("Event", back_populates="attendees")
```

#### CalendarSync 모델

```python
class CalendarSync(Base):
    __tablename__ = "calendar_syncs"
    
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False, index=True)
    sync_token = Column(String(512), nullable=True)  # Google Calendar sync token
    last_sync_at = Column(DateTime, nullable=True)
    status = Column(String(50), default="idle")  # idle, syncing, failed
    error_log = Column(JSON, nullable=True)
    created_at = Column(DateTime, default=datetime.utcnow)
    
    # Relationships
    user = relationship("User", back_populates="calendar_syncs")
```

### 6.2 Pydantic 스키마

#### 요청/응답 스키마

```python
from pydantic import BaseModel, EmailStr, Field, validator
from datetime import datetime
from typing import Optional, List
from enum import Enum

class EventCreateRequest(BaseModel):
    """일정 생성 요청"""
    natural_language_input: str = Field(..., min_length=1, max_length=1000, description="자연어 일정 입력")
    
    class Config:
        json_schema_extra = {
            "example": {
                "natural_language_input": "내일 오후 3시에 김대리와 회의"
            }
        }

class EventResponse(BaseModel):
    """일정 응답"""
    id: str
    title: str
    description: Optional[str]
    start_time: datetime
    end_time: datetime
    timezone: str
    location: Optional[str]
    is_all_day: bool
    recurrence_rule: Optional[str]
    status: str
    google_event_id: Optional[str]
    natural_language_input: str
    attendees: List['AttendeeResponse']
    created_at: datetime
    updated_at: datetime
    
    class Config:
        from_attributes = True

class AttendeeResponse(BaseModel):
    """참석자 응답"""
    email: str
    name: Optional[str]
    response_status: str
    
    class Config:
        from_attributes = True

class UserResponse(BaseModel):
    """사용자 응답"""
    id: str
    email: EmailStr
    name: str
    profile_image_url: Optional[str]
    created_at: datetime
    
    class Config:
        from_attributes = True
```

### 6.3 데이터베이스 인덱스 전략

```sql
-- 사용자 이메일 조회 최적화
CREATE INDEX idx_users_email ON users(email);

-- 일정 조회 최적화
CREATE INDEX idx_events_user_id ON events(user_id);
CREATE INDEX idx_events_start_time ON events(start_time);
CREATE INDEX idx_events_google_event_id ON events(google_event_id);
CREATE INDEX idx_events_status ON events(status);

-- 복합 인덱스: 사용자별 특정 기간 일정 조회
CREATE INDEX idx_events_user_start ON events(user_id, start_time DESC);

-- 참석자 조회 최적화
CREATE INDEX idx_event_attendees_event_id ON event_attendees(event_id);
CREATE INDEX idx_event_attendees_email ON event_attendees(email);
```

---

## 7. API 사양

### 7.1 RESTful API 엔드포인트

#### 기본 정보
- **Base URL**: `https://api.calendar-agent.com/api/v1`
- **Protocol**: HTTPS only
- **Content-Type**: `application/json`
- **Authentication**: Bearer Token (JWT)

### 7.2 인증 API

#### 구글 로그인 시작
```http
GET /api/v1/auth/google/authorize
```

**Response**
```json
{
    "authorization_url": "https://accounts.google.com/o/oauth2/v2/auth?client_id=..."
}
```

#### 구글 OAuth 콜백
```http
POST /api/v1/auth/google/callback
Content-Type: application/json
```

**Request Body**
```json
{
    "code": "authorization_code",
    "state": "random_state"
}
```

**Response**
```json
{
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "token_type": "bearer",
    "expires_in": 86400,
    "user": {
        "id": "uuid",
        "email": "user@example.com",
        "name": "홍길동",
        "profile_image_url": "https://..."
    }
}
```

#### 토큰 갱신
```http
POST /api/v1/auth/refresh
Authorization: Bearer <refresh_token>
```

**Response**
```json
{
    "access_token": "new_access_token",
    "expires_in": 86400
}
```

### 7.3 일정 API

#### 일정 생성 (자연어)
```http
POST /api/v1/events/parse
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request Body**
```json
{
    "natural_language_input": "내일 오후 3시에 김대리와 회의"
}
```

**Response (200 OK)**
```json
{
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "김대리와 회의",
    "description": null,
    "start_time": "2025-10-30T15:00:00+09:00",
    "end_time": "2025-10-30T16:00:00+09:00",
    "timezone": "Asia/Seoul",
    "location": null,
    "is_all_day": false,
    "recurrence_rule": null,
    "status": "synced",
    "google_event_id": "abc123xyz",
    "natural_language_input": "내일 오후 3시에 김대리와 회의",
    "attendees": [
        {
            "email": "kim@example.com",
            "name": "김대리",
            "response_status": "needsAction"
        }
    ],
    "created_at": "2025-10-29T10:30:00+09:00",
    "updated_at": "2025-10-29T10:30:00+09:00"
}
```

**Error Responses**
```json
// 400 Bad Request - 파싱 실패
{
    "detail": "일정 제목과 시작 시간을 파악할 수 없습니다. 더 구체적으로 입력해주세요."
}

// 401 Unauthorized
{
    "detail": "인증이 필요합니다"
}

// 422 Unprocessable Entity
{
    "detail": "AI 파싱 실패: 입력을 이해할 수 없습니다"
}

// 500 Internal Server Error
{
    "detail": "구글 캘린더 동기화 실패: 연결 오류"
}
```

#### 일정 목록 조회
```http
GET /api/v1/events?start_date=2025-10-01&end_date=2025-10-31&limit=50&offset=0
Authorization: Bearer <access_token>
```

**Query Parameters**
| 파라미터 | 타입 | 필수 | 설명 |
|---------|------|------|------|
| start_date | date | No | 조회 시작 날짜 (YYYY-MM-DD) |
| end_date | date | No | 조회 종료 날짜 (YYYY-MM-DD) |
| limit | int | No | 페이지 크기 (기본: 50, 최대: 100) |
| offset | int | No | 오프셋 (기본: 0) |
| status | string | No | 상태 필터 (pending, synced, failed) |

**Response**
```json
{
    "total": 125,
    "limit": 50,
    "offset": 0,
    "data": [
        {
            "id": "550e8400-e29b-41d4-a716-446655440000",
            "title": "김대리와 회의",
            "start_time": "2025-10-30T15:00:00+09:00",
            "end_time": "2025-10-30T16:00:00+09:00",
            "status": "synced",
            "google_event_id": "abc123xyz"
        }
    ]
}
```

#### 일정 상세 조회
```http
GET /api/v1/events/{event_id}
Authorization: Bearer <access_token>
```

**Response (200 OK)**
```json
{
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "김대리와 회의",
    "description": null,
    "start_time": "2025-10-30T15:00:00+09:00",
    "end_time": "2025-10-30T16:00:00+09:00",
    "timezone": "Asia/Seoul",
    "location": null,
    "is_all_day": false,
    "recurrence_rule": null,
    "status": "synced",
    "google_event_id": "abc123xyz",
    "attendees": [],
    "created_at": "2025-10-29T10:30:00+09:00",
    "updated_at": "2025-10-29T10:30:00+09:00"
}
```

#### 일정 수정
```http
PUT /api/v1/events/{event_id}
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request Body**
```json
{
    "title": "프로젝트 회의 (수정)",
    "start_time": "2025-10-30T14:00:00+09:00",
    "end_time": "2025-10-30T15:00:00+09:00",
    "location": "3층 회의실"
}
```

**Response (200 OK)**
```json
{
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "title": "프로젝트 회의 (수정)",
    "start_time": "2025-10-30T14:00:00+09:00",
    "end_time": "2025-10-30T15:00:00+09:00",
    "location": "3층 회의실",
    "status": "synced",
    "updated_at": "2025-10-29T11:00:00+09:00"
}
```

#### 일정 삭제
```http
DELETE /api/v1/events/{event_id}
Authorization: Bearer <access_token>
```

**Response (204 No Content)**

### 7.4 캘린더 동기화 API

#### 수동 동기화 트리거
```http
POST /api/v1/calendar/sync
Authorization: Bearer <access_token>
```

**Response (202 Accepted)**
```json
{
    "message": "동기화가 시작되었습니다",
    "task_id": "task_uuid"
}
```

#### 동기화 상태 조회
```http
GET /api/v1/calendar/sync/status
Authorization: Bearer <access_token>
```

**Response**
```json
{
    "status": "syncing",
    "last_sync_at": "2025-10-29T10:00:00+09:00",
    "events_synced": 45,
    "errors": []
}
```

### 7.5 사용자 API

#### 내 정보 조회
```http
GET /api/v1/users/me
Authorization: Bearer <access_token>
```

**Response**
```json
{
    "id": "user_uuid",
    "email": "user@example.com",
    "name": "홍길동",
    "profile_image_url": "https://...",
    "created_at": "2025-10-01T00:00:00+09:00"
}
```

#### 내 정보 수정
```http
PATCH /api/v1/users/me
Authorization: Bearer <access_token>
Content-Type: application/json
```

**Request Body**
```json
{
    "name": "홍길동 (수정)"
}
```

**Response (200 OK)**
```json
{
    "id": "user_uuid",
    "email": "user@example.com",
    "name": "홍길동 (수정)",
    "updated_at": "2025-10-29T11:00:00+09:00"
}
```

### 7.6 에러 응답 표준

모든 API 에러는 다음 형식을 따릅니다:

```json
{
    "detail": "에러 메시지",
    "error_code": "ERROR_CODE",
    "timestamp": "2025-10-29T10:30:00+09:00",
    "path": "/api/v1/events"
}
```

#### HTTP 상태 코드

| 코드 | 의미 | 사용 예시 |
|------|------|----------|
| 200 | OK | 성공 |
| 201 | Created | 리소스 생성 성공 |
| 204 | No Content | 삭제 성공 |
| 400 | Bad Request | 잘못된 요청 |
| 401 | Unauthorized | 인증 실패 |
| 403 | Forbidden | 권한 없음 |
| 404 | Not Found | 리소스 없음 |
| 422 | Unprocessable Entity | 유효성 검증 실패 |
| 429 | Too Many Requests | Rate Limit 초과 |
| 500 | Internal Server Error | 서버 에러 |
| 503 | Service Unavailable | 서비스 이용 불가 |

### 7.7 Rate Limiting

- **일반 사용자**: 100 요청/분
- **프리미엄 사용자**: 500 요청/분
- **Rate Limit 헤더**:
  ```
  X-RateLimit-Limit: 100
  X-RateLimit-Remaining: 95
  X-RateLimit-Reset: 1698765432
  ```

---

## 8. 비기능적 요구사항

### 8.1 성능 요구사항

#### 응답 시간
| 작업 | 목표 | 최대 |
|------|------|------|
| API 응답 (일반) | < 200ms | < 500ms |
| AI 파싱 | < 2초 | < 5초 |
| 구글 캘린더 동기화 | < 3초 | < 10초 |
| 페이지 로드 (Frontend) | < 1초 | < 3초 |

#### 처리량
- **동시 사용자**: 1,000명
- **초당 요청**: 100 RPS
- **일일 일정 생성**: 10,000건

#### 확장성 목표
- **수평 확장**: 백엔드 서버 자동 스케일링
- **데이터베이스**: Read Replica 구성
- **캐싱**: Redis Cluster 구성

### 8.2 보안 요구사항

#### 인증 및 권한
- **OAuth 2.0**: 구글 인증 사용
- **JWT**: Access Token (1일), Refresh Token (30일)
- **토큰 저장**: HttpOnly 쿠키 또는 LocalStorage (XSS 주의)
- **CSRF 보호**: CSRF 토큰 사용

#### 데이터 보안
- **전송 암호화**: TLS 1.3
- **저장 암호화**: 
  - Access Token: AES-256 암호화
  - Refresh Token: 해시 저장
- **민감 정보**: 환경 변수로 관리 (AWS Secrets Manager)

#### API 보안
- **Rate Limiting**: IP 기반 제한
- **Input Validation**: Pydantic 스키마 검증
- **SQL Injection 방지**: ORM (SQLAlchemy) 사용
- **XSS 방지**: React 기본 escaping + DOMPurify

#### 컴플라이언스
- **GDPR**: 사용자 데이터 삭제 요청 지원
- **개인정보보호**: 최소 데이터 수집 원칙

### 8.3 가용성 요구사항

#### SLA (Service Level Agreement)
- **가동률**: 99.5% (월 4시간 다운타임 허용)
- **장애 복구 시간 (RTO)**: 1시간
- **데이터 복구 시점 (RPO)**: 1시간

#### 고가용성 설계
- **다중 AZ 배포**: AWS Multi-AZ
- **로드 밸런서**: ALB (Application Load Balancer)
- **데이터베이스**: PostgreSQL Primary-Standby 구성
- **백업**: 일일 자동 백업 (7일 보관)

### 8.4 모니터링 및 로깅

#### 모니터링 지표
- **시스템 메트릭**: CPU, 메모리, 디스크, 네트워크
- **애플리케이션 메트릭**: 
  - 요청 수, 응답 시간, 에러율
  - AI 파싱 성공률, 평균 파싱 시간
  - 구글 API 호출 성공률
- **비즈니스 메트릭**:
  - 일일 활성 사용자 (DAU)
  - 일정 생성 수
  - 사용자 유지율

#### 로깅 전략
```python
import logging
from pythonjsonlogger import jsonlogger

# JSON 포맷 로깅
logHandler = logging.StreamHandler()
formatter = jsonlogger.JsonFormatter(
    fmt='%(asctime)s %(name)s %(levelname)s %(message)s'
)
logHandler.setFormatter(formatter)
logger = logging.getLogger()
logger.addHandler(logHandler)
logger.setLevel(logging.INFO)

# 로그 예시
logger.info("Event created", extra={
    "user_id": "uuid",
    "event_id": "uuid",
    "natural_input": "내일 오후 3시 회의",
    "parsing_time_ms": 1234
})
```

#### 로그 레벨
- **DEBUG**: 개발 환경 디버깅
- **INFO**: 일반 정보 (이벤트 생성, API 호출)
- **WARNING**: 경고 (재시도, 느린 응답)
- **ERROR**: 에러 (파싱 실패, API 에러)
- **CRITICAL**: 치명적 에러 (DB 연결 실패, 서비스 중단)

#### 알림 설정
- **Slack/Email 알림**:
  - 에러율 > 5%
  - 응답 시간 > 5초
  - 가동률 < 99%
  - DB 연결 실패

### 8.5 테스트 요구사항

#### 단위 테스트
- **커버리지**: 최소 80%
- **도구**: pytest
- **범위**: 모든 서비스 로직, 유틸리티 함수

```python
# 테스트 예시
def test_parse_event_success():
    agent = CalendarAgentService(api_key="test_key")
    result = agent.parse_event("내일 오후 3시 회의")
    
    assert result['title'] is not None
    assert result['start_time'] is not None
    assert 'T15:00:00' in result['start_time']
```

#### 통합 테스트
- **API 테스트**: FastAPI TestClient
- **DB 테스트**: 테스트 DB 사용
- **외부 API Mock**: pytest-mock

#### E2E 테스트
- **도구**: Playwright, Cypress
- **시나리오**:
  1. 로그인
  2. 자연어로 일정 입력
  3. 일정 생성 확인
  4. 구글 캘린더 동기화 확인

#### 성능 테스트
- **도구**: Locust, k6
- **시나리오**: 
  - 100 동시 사용자
  - 10분간 일정 생성 요청
  - 응답 시간 < 5초, 에러율 < 1%

### 8.6 배포 및 운영

#### 배포 전략
- **Blue-Green 배포**: 무중단 배포
- **롤백 계획**: 이전 버전으로 즉시 롤백 가능
- **카나리 배포**: 신규 버전 10% 트래픽 → 100%

#### CI/CD 파이프라인
```yaml
# GitHub Actions 예시
name: CI/CD

on:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - name: Run tests
        run: pytest --cov=app tests/
      
  build:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Build Docker image
        run: docker build -t calendar-agent:${{ github.sha }} .
      
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to AWS ECS
        run: aws ecs update-service --service calendar-agent --force-new-deployment
```

#### 환경 구성
| 환경 | 용도 | 배포 주기 |
|------|------|----------|
| Development | 개발 및 테스트 | 자동 (Push 시) |
| Staging | QA 및 통합 테스트 | 수동 승인 |
| Production | 실제 서비스 | 수동 승인 + 검증 |

### 8.7 장애 대응

#### 장애 시나리오 및 대응

| 장애 유형 | 감지 방법 | 대응 방안 | 복구 시간 |
|----------|----------|----------|----------|
| AI API 장애 | 에러율 모니터링 | Fallback: 규칙 기반 파싱 | < 5분 |
| 구글 API 장애 | API 응답 모니터링 | 큐에 저장 후 재시도 | < 1시간 |
| DB 장애 | Health Check 실패 | Failover to Standby | < 5분 |
| 서버 장애 | ALB Health Check | Auto Scaling 신규 인스턴스 | < 10분 |

#### 재해 복구 (DR)
- **백업 주기**: 일일 (자정)
- **백업 보관**: 7일
- **복구 테스트**: 월 1회

---

## 9. 개발 로드맵

### 9.1 Phase 1: MVP (4주)

#### Week 1-2: 기반 구축
- [ ] 프로젝트 초기 설정
- [ ] 데이터베이스 스키마 설계 및 마이그레이션
- [ ] 구글 OAuth 인증 구현
- [ ] 기본 API 구조 (FastAPI)
- [ ] React 프로젝트 세팅

#### Week 3-4: 핵심 기능
- [ ] AI 에이전트 구현 (LangChain + GPT-4)
- [ ] 자연어 파싱 API
- [ ] 구글 캘린더 API 연동
- [ ] 일정 생성 UI
- [ ] 일정 목록 조회

### 9.2 Phase 2: 기능 확장 (4주)

#### Week 5-6
- [ ] 일정 수정/삭제 기능
- [ ] 참석자 관리
- [ ] 반복 일정 지원
- [ ] 캘린더 뷰 구현

#### Week 7-8
- [ ] 캐싱 시스템 (Redis)
- [ ] 백그라운드 작업 (Celery)
- [ ] 일정 동기화 자동화
- [ ] 알림 기능

### 9.3 Phase 3: 최적화 및 배포 (2주)

#### Week 9
- [ ] 성능 최적화
- [ ] 보안 강화
- [ ] 테스트 코드 작성
- [ ] 문서화

#### Week 10
- [ ] Docker 컨테이너화
- [ ] CI/CD 파이프라인 구축
- [ ] 프로덕션 배포
- [ ] 모니터링 설정

---

## 10. 기술적 제약 및 가정

### 10.1 제약사항

#### 외부 API 의존성
- **구글 캘린더 API**: 
  - Rate Limit: 1,000 요청/100초
  - 쿼터 초과 시 서비스 제한
- **OpenAI API**:
  - Rate Limit: Tier에 따라 다름
  - 비용: 입력 토큰당 과금

#### 기술적 한계
- **자연어 이해**: 모호한 표현은 파싱 실패 가능
- **시간대 처리**: 복잡한 시간대 변환은 수동 검증 필요
- **반복 일정**: RRULE 복잡도에 따라 제한

### 10.2 가정

- 사용자는 구글 계정을 보유하고 있음
- 사용자는 한국어 또는 영어를 사용함
- 대부분의 일정은 단일 날짜/시간으로 표현 가능
- 사용자는 구글 캘린더를 주요 도구로 사용함

### 10.3 향후 개선 사항

- 다른 캘린더 서비스 통합 (Outlook, Apple Calendar)
- 음성 입력 지원
- 스마트 일정 추천
- 일정 충돌 감지 및 해결
- 모바일 앱 (React Native)
- 다국어 확대 (일본어, 중국어 등)

---

## 11. 부록

### 11.1 환경 변수 목록

```bash
# Backend (.env)
DATABASE_URL=postgresql://user:password@localhost:5432/calendar_agent
REDIS_URL=redis://localhost:6379/0

# Google OAuth
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8000/api/v1/auth/google/callback

# OpenAI
OPENAI_API_KEY=sk-...

# JWT
JWT_SECRET_KEY=your_secret_key_here
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=1440  # 24 hours

# Celery
CELERY_BROKER_URL=redis://localhost:6379/0
CELERY_RESULT_BACKEND=redis://localhost:6379/0

# Frontend (.env)
REACT_APP_API_URL=http://localhost:8000
REACT_APP_GOOGLE_CLIENT_ID=your_client_id
```

### 11.2 Docker Compose 구성

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: calendar_agent
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  backend:
    build: ./backend
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=postgresql://user:password@postgres:5432/calendar_agent
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - postgres
      - redis
    volumes:
      - ./backend:/app

  celery:
    build: ./backend
    command: celery -A app.tasks.celery_app worker --loglevel=info
    environment:
      - DATABASE_URL=postgresql://user:password@postgres:5432/calendar_agent
      - REDIS_URL=redis://redis:6379/0
    depends_on:
      - postgres
      - redis

  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    environment:
      - REACT_APP_API_URL=http://localhost:8000
    volumes:
      - ./frontend:/app
      - /app/node_modules

volumes:
  postgres_data:
```

### 11.3 주요 라이브러리 버전

#### Backend (Python)
```txt
fastapi==0.104.1
uvicorn[standard]==0.24.0
sqlalchemy==2.0.23
alembic==1.12.1
pydantic==2.5.0
python-jose[cryptography]==3.3.0
passlib[bcrypt]==1.7.4
python-multipart==0.0.6
redis==5.0.1
celery==5.3.4
langchain==0.1.0
openai==1.3.5
google-auth==2.25.2
google-auth-oauthlib==1.2.0
google-api-python-client==2.110.0
python-dateutil==2.8.2
pytz==2023.3
pytest==7.4.3
pytest-cov==4.1.0
pytest-asyncio==0.21.1
```

#### Frontend (Node.js)
```json
{
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-router-dom": "^6.20.0",
    "@reduxjs/toolkit": "^2.0.0",
    "react-redux": "^9.0.0",
    "@mui/material": "^5.14.0",
    "@mui/icons-material": "^5.14.0",
    "@emotion/react": "^11.11.0",
    "@emotion/styled": "^11.11.0",
    "axios": "^1.6.0",
    "date-fns": "^2.30.0",
    "react-query": "^3.39.0"
  },
  "devDependencies": {
    "@types/react": "^18.2.0",
    "@types/react-dom": "^18.2.0",
    "@vitejs/plugin-react": "^4.2.0",
    "vite": "^5.0.0",
    "typescript": "^5.3.0",
    "eslint": "^8.55.0",
    "prettier": "^3.1.0"
  }
}
```

---

## 12. 성공 기준

### 12.1 기술적 성공 지표
- [ ] AI 파싱 정확도 > 90%
- [ ] API 응답 시간 < 500ms (P95)
- [ ] 시스템 가동률 > 99.5%
- [ ] 구글 캘린더 동기화 성공률 > 95%
- [ ] 테스트 커버리지 > 80%

### 12.2 비즈니스 성공 지표
- [ ] 일정 생성 시간 단축 > 80%
- [ ] 사용자 만족도 > 4.5/5.0
- [ ] 일일 활성 사용자 (DAU) > 500명
- [ ] 일정 생성 성공률 > 95%
- [ ] 사용자 유지율 (30일) > 60%

---

## 13. 변경 이력

| 버전 | 날짜 | 변경 내용 | 작성자 |
|------|------|----------|--------|
| 1.0.0 | 2025-10-29 | 초기 서비스 계약서 작성 | AI Agent |

---

## 14. 승인 및 서명

### 14.1 개발팀 승인
- **프론트엔드 리드**: _________________ 날짜: _______
- **백엔드 리드**: _________________ 날짜: _______
- **AI/ML 엔지니어**: _________________ 날짜: _______

### 14.2 제품팀 승인
- **제품 매니저**: _________________ 날짜: _______
- **기술 책임자**: _________________ 날짜: _______

---

**문서 종료**

이 서비스 계약서는 구글 캘린더 AI 에이전트 애플리케이션의 설계, 개발, 배포에 대한 포괄적인 가이드를 제공합니다. 모든 이해관계자는 이 문서를 기반으로 프로젝트를 진행하며, 필요 시 변경 사항을 문서화하여 버전 관리를 수행합니다.
