# เอกสารระบบ API สำหรับดึงวิดีโอ TikTok (Playwright + FastAPI)

## 1) ภาพรวม

- **FastAPI**
  - ให้บริการ REST API ครบชุด: สร้างโปรไฟล์/ล็อกอิน, ดึงวิดีโอ (ซิงก์), ตรวจ/ปิด session, ตรวจ/ลบโปรไฟล์
  - จัดการอายุระบบผ่าน lifespan: start() สร้าง SessionManager + janitor, stop() ปิดทั้งหมด

- **SessionManager**
  - map username_full -> UserSession
  - serialize งานต่อผู้ใช้ด้วย sess.lock (หนึ่งผู้ใช้ทำงานทีละงาน)
  - janitor_loop:
    - idle ≥ API_IDLE_TIMEOUT_SEC: ปิด session อัตโนมัติ (ถ้าไม่ติด lock)

- **TikTokScraper**
  - ตัวห่อ Playwright: เปิด Chromium แบบ persistent ต่อโปรไฟล์ (เก็บ cookies/session)
  - มีคำสั่งควบคุมพื้นฐานพร้อม human-like delays
  - (เตรียมไว้) remote debugging port สำหรับ LLM Agent (ยังไม่ได้ใช้งาน - ใช้ fallback แทน)

- **SessionWarmer**
  - ใช้ LLM Agent (browser_use + Groq/OpenAI) เพื่อจำลองการใช้งานจริง
  - มี fallback สำหรับกรณีไม่มี LLM Agent

- **ChatGroqCustom**
  - Custom wrapper สำหรับ Groq LLM ให้ใช้กับ browser_use

- **Utilities**
  - จัดการโฟลเดอร์/ไฟล์ (profiles), JSON, ตรวจสอบวันที่วิดีโอ, URL deduplication

### System Architecture

```mermaid
graph TB
    subgraph Client
        N8N[n8n Workflow]
        API_CLIENT[API Client]
    end
    
    subgraph FastAPI
        EP[Endpoints]
        SM[SessionManager]
        JL[Janitor Loop]
    end
    
    subgraph Sessions
        US1[UserSession 1]
        US2[UserSession 2]
    end
    
    subgraph Scraper
        TS[TikTokScraper]
        SW[SessionWarmer]
        PW[Playwright Browser]
    end
    
    subgraph Storage
        PROF[Profiles]
        URLS[scraped_urls.json]
    end
    
    N8N --> EP
    API_CLIENT --> EP
    EP --> SM
    SM --> US1
    SM --> US2
    JL --> SM
    US1 --> TS
    US2 --> TS
    TS --> PW
    SW --> PW
    TS --> URLS
    US1 --> PROF
    US2 --> PROF
```

## 2) ตัวแปรแวดล้อมและโครงสร้างข้อมูล

### ENV/Config (Settings class)

| ตัวแปร | ค่าเริ่มต้น | คำอธิบาย |
|--------|------------|----------|
| base_profile_dir | T_DATA/profiles | ที่เก็บโปรไฟล์ per-user |
| base_output_dir | T_DATA/outputs | ที่เก็บไฟล์ผลลัพธ์ |
| base_log_dir | T_DATA/logs | ที่เก็บ log |
| api_idle_timeout_sec | 600 | idle สูงสุดก่อนปิด session (10 นาที) |
| groq_api_key | - | API key สำหรับ Groq LLM |
| api_token | - | Token สำหรับ API authentication |
| max_scrape_results | 100 | จำนวนผลลัพธ์สูงสุดต่อ keyword |
| rate_limit | 10/minute | Rate limit ของ API |
| max_days_old | 1 | กรองวิดีโอเก่ากว่า n วัน |
| enable_dedup | true | เปิดการกรอง URL ซ้ำ |
| scraped_urls_file | scraped_data/scraped_urls.json | ไฟล์เก็บ URL ที่ดึงแล้ว |

### โครงสร้างไดเรกทอรีข้อมูล

```
T_DATA/
├── profiles/<username_safe>/     เก็บข้อมูลเซสชัน/คุกกี้แยกตามผู้ใช้
│   └── session_state.json        เก็บสถานะ session
├── logs/                         ไฟล์ log
└── outputs/                      ผลลัพธ์ scraping

scraped_data/
└── scraped_urls.json             รายการ URL ที่เคย scrape แล้ว (สำหรับ dedup)
```

## 3) Utilities ด้านพาธ/ไฟล์

| ฟังก์ชัน | คำอธิบาย |
|---------|---------|
| to_safe_name(username_full) | แปลงชื่อผู้ใช้ให้ปลอดภัยโดยตัดส่วนหลัง '@' หากมี |
| user_dirs(username_safe) | สร้างและคืนพาธโฟลเดอร์ย่อยของผู้ใช้ (profile_dir, log_dir, output_dir) |
| profile_has_data(profile_dir) | ตรวจว่าโฟลเดอร์โปรไฟล์มีอยู่และไม่ว่าง |

## 4) URL Deduplication

| ฟังก์ชัน | คำอธิบาย |
|---------|---------|
| load_scraped_urls() | โหลด URLs ที่เคย scrape แล้วจากไฟล์ JSON เป็น set |
| save_scraped_url(url) | บันทึก URL ที่ scrape แล้วลงไฟล์ JSON |
| is_video_within_days(post_date_str, max_days) | ตรวจสอบว่าวิดีโออยู่ในช่วงเวลาที่กำหนด |

## 5) Browser PID Utilities

| ฟังก์ชัน | คำอธิบาย |
|---------|---------|
| get_free_port() | ขอพอร์ตว่างจากระบบ |
| find_pid_by_port(port) | ค้นหา PID ของ Chrome/Chromium ที่ใช้ remote-debugging-port |

## 6) ChatGroqCustom — Custom Groq LLM Wrapper

Custom wrapper สำหรับ Groq LLM ให้ใช้กับ browser_use

### แอตทริบิวต์
| ชื่อ | คำอธิบาย |
|-----|---------|
| _model_name | ชื่อโมเดล (default: llama-3.1-8b-instant) |
| api_key | Groq API key |
| client | Groq client instance |

### เมธอด
| ชื่อ | คำอธิบาย |
|-----|---------|
| model_name | Property คืนชื่อโมเดล |
| model | Property คืนชื่อโมเดล |
| provider | Property คืน "groq" |
| generate_response(messages, **kwargs) | สร้าง response จาก LLM |
| _get_api_key() | ดึง API key |

## 7) SessionWarmer — อุ่นเซสชันเพื่อป้องกัน CAPTCHA

### แอตทริบิวต์
| ชื่อ | คำอธิบาย |
|-----|---------|
| page | Playwright Page object |
| browser_pid | PID ของ browser |
| controller | browser_use Controller |
| llm | LLM instance (OpenAI หรือ Groq) |
| browser_session | BrowserSession สำหรับ browser_use |
| agent | browser_use Agent |

### เมธอด

| ชื่อ | คำอธิบาย |
|-----|---------|
| __init__(page, browser_pid) | เริ่มต้น SessionWarmer, เตรียม LLM Agent |
| warm_session(duration_minutes, actions) | รัน Agent เพื่ออุ่นเซสชัน |
| _fallback_warming(duration_minutes) | วิธี fallback: เลื่อน/ดูวิดีโอ/กด Like แบบ keyboard |

### การทำงาน
1. พยายามใช้ LLM Agent (OpenAI หรือ Groq) ก่อน
2. ถ้าไม่มี/ล้มเหลว ใช้ fallback warming
3. Fallback จะ:
   - กด ArrowDown เพื่อเลื่อนดูวิดีโอ
   - สุ่มรอ 5-15 วินาที/วิดีโอ
   - สุ่มกด 'L' เพื่อ Like (โอกาส 30%)

## 8) TikTokScraper — ตัวห่อ Playwright

### แอตทริบิวต์
| ชื่อ | คำอธิบาย |
|-----|---------|
| headless | รัน browser แบบ headless หรือไม่ |
| session_state_file | ไฟล์เก็บสถานะ session |
| browser_data_dir | โฟลเดอร์โปรไฟล์ per-user |
| remote_debugging_port | พอร์ต remote debugging แบบสุ่ม |
| playwright | Playwright instance |
| browser | Browser instance |
| context | BrowserContext instance |
| page | Page instance |
| browser_pid | PID ของ browser |

### เมธอด Human-Like

| ชื่อ | คำอธิบาย |
|-----|---------|
| human_delay(min_sec, max_sec) | หน่วงเวลาแบบสุ่มเหมือนมนุษย์ (default 1-3 วินาที) |
| human_mouse_move() | เลื่อนเมาส์แบบสุ่มเหมือนมนุษย์ |
| human_scroll(direction, smooth) | Scroll แบบนุ่มนวลเหมือนมนุษย์ |
| human_type(selector, text) | พิมพ์ข้อความแบบมนุษย์ (ช้าๆ) |
| simulate_human_before_action() | จำลองพฤติกรรมมนุษย์ก่อนทำ action สำคัญ |

### เมธอดหลัก

| ชื่อ | คำอธิบาย |
|-----|---------|
| init_browser() | เริ่มต้น browser และ Context |
| save_session() | บันทึกสถานะ session ลงไฟล์ |
| check_login_status() | ตรวจสอบสถานะ login |
| search_and_get_video_urls(keyword, max_results) | ค้นหาและดึง URLs ของวิดีโอตาม keyword |
| extract_from_json_robust(video_url) | ดึงข้อมูลวิดีโอจาก page JSON |
| quick_check_video_date(video_url) | เช็ควันที่วิดีโอแบบเร็ว |
| scrape_video_text_data(video_url) | ดึงข้อมูลวิดีโอแบบเต็ม (fallback) |
| parse_with_bs4_fallback(html_content, video_url) | Parse HTML ด้วย BeautifulSoup (fallback) |
| close() | ปิด browser อย่างปลอดภัย |

### การค้นหาวิดีโอ (search_and_get_video_urls)

1. ไปหน้า For You ก่อน (anti rate-limit)
2. รอ 10-20 วินาที
3. ไปหน้า search พร้อม sort_type=2 (ล่าสุด)
4. Scroll และเก็บ URLs จนครบ max_results
5. ใช้หลาย selectors เพื่อหา video links:
   - `a[href*="/video/"]`
   - `div[class*="DivItemContainer"] a`
   - `div[data-e2e="recommend-list-item-container"] a`

### การดึงข้อมูลวิดีโอ (extract_from_json_robust)

1. ไปหน้าวิดีโอ
2. หา `<script id="__UNIVERSAL_DATA_FOR_REHYDRATION__">`
3. Parse JSON และดึงข้อมูล:
   - description, author, views, likes, comments, shares
   - post_date, video_url
4. ถ้าไม่พบ JSON ใช้ BS4 fallback

## 9) UserSession — เซสชันของผู้ใช้แต่ละคน

### แอตทริบิวต์
| ชื่อ | คำอธิบาย |
|-----|---------|
| username_full | ชื่อผู้ใช้เต็ม |
| username_safe | ชื่อผู้ใช้ที่ปลอดภัย |
| browser_data_dir | โฟลเดอร์โปรไฟล์ |
| lock | asyncio.Lock สำหรับ serialize งาน |
| last_used | เวลาใช้งานล่าสุด |
| scraper | TikTokScraper instance |
| closed | สถานะปิด |
| _stop_flag | Flag สำหรับหยุดงาน |

### เมธอด
| ชื่อ | คำอธิบาย |
|-----|---------|
| touch() | อัปเดตเวลาใช้งานล่าสุด |
| should_stop() | ตรวจสอบว่าควรหยุดทำงานหรือไม่ |
| cleanup(force_close) | ทำความสะอาด: ปิด modal, save session |
| ensure_scraper(headless) | เปิด TikTokScraper แบบ lazy |
| close(force) | ปิด session และ scraper |

## 10) SessionManager — จัดการเซสชันทั้งหมด

### แอตทริบิวต์
| ชื่อ | คำอธิบาย |
|-----|---------|
| idle_timeout_sec | timeout สำหรับปิด session อัตโนมัติ |
| sessions | Dict เก็บ UserSession ทั้งหมด |
| _janitor_task | Task สำหรับ janitor loop |
| _stop_evt | Event สำหรับหยุด janitor |

### เมธอด
| ชื่อ | คำอธิบาย |
|-----|---------|
| get_or_create(username_full) | คืน session เดิม หรือสร้างใหม่ |
| run_for_user(username_full, coro_func) | รัน coroutine พร้อม lock ของ user |
| janitor_loop() | ตรวจ idle และปิด session อัตโนมัติ |
| start() | เริ่ม janitor loop |
| stop() | หยุดและปิด session ทั้งหมด |

### Janitor Loop
- รันทุก 10 วินาที
- ตรวจแต่ละ session:
  - idle > idle_timeout_sec และ lock ว่าง: ปิด session
  - log เวลา idle และ timeout ที่เหลือ

```mermaid
flowchart TD
    A[เริ่ม Janitor Loop] --> B[รอ 10 วินาที]
    B --> C[ตรวจแต่ละ Session]
    
    C --> D{Session idle > timeout?}
    D -->|No| E[Log สถานะ]
    D -->|Yes| F{Lock ว่าง?}
    F -->|No| E
    F -->|Yes| G[ปิด Session]
    G --> E
    
    E --> H{Sessions หมด?}
    H -->|No| C
    H -->|Yes| B
```

## 11) API Endpoints และ Models

### Pydantic Models

**ScrapeRequest**
| Field | Type | คำอธิบาย |
|-------|------|---------|
| username | str | ชื่อผู้ใช้ (required) |
| keyword | Optional[str] | keyword เดียว |
| keywords | Optional[List[str]] | หลาย keywords (max 10) |
| max_results | int | จำนวนต่อ keyword (default: 10) |
| headless | bool | รัน headless หรือไม่ (default: true) |

**LoginRequest**
| Field | Type | คำอธิบาย |
|-------|------|---------|
| username | str | ชื่อผู้ใช้ (required) |
| headless | bool | รัน headless หรือไม่ (default: false) |

**LoginResponse**
| Field | Type | คำอธิบาย |
|-------|------|---------|
| status | Literal | "success", "waiting_for_login", "logged_in", "failed" |
| username_safe | str | ชื่อผู้ใช้ที่ safe |
| profile_dir | str | path ของ profile |
| message | str | ข้อความ |
| is_logged_in | bool | สถานะ login |

**ProfileInfo**
| Field | Type | คำอธิบาย |
|-------|------|---------|
| username | str | ชื่อผู้ใช้ |
| profile_dir | str | path ของ profile |
| exists | bool | มี profile หรือไม่ |
| size_mb | float | ขนาด profile (MB) |
| is_active | bool | session กำลังทำงานหรือไม่ |

---

### Endpoints

#### 1) POST /create-profile-and-login
สร้างโปรไฟล์และล็อกอิน TikTok

**Request:** `LoginRequest`
**Response:** `LoginResponse`

**การทำงาน:**
1. สร้างโฟลเดอร์ profile ถ้ายังไม่มี
2. เปิด browser (non-headless)
3. ไปหน้า tiktok.com
4. รอผู้ใช้ login ด้วยตัวเอง
5. บันทึก session เมื่อ login สำเร็จ

---

#### 2) POST /login-confirm
บันทึก session หลัง login และเปลี่ยนเป็น headless

**Request:** `LoginRequest`
**Response:** `LoginResponse`

**Login Flow Diagram:**

```mermaid
sequenceDiagram
    participant User
    participant API
    participant Browser
    participant TikTok
    
    User->>API: POST /create-profile-and-login
    API->>Browser: เปิด Browser (non-headless)
    Browser->>TikTok: ไปหน้า tiktok.com
    Note over User,Browser: ผู้ใช้ Login ด้วยตัวเอง
    User->>API: POST /login-confirm
    API->>Browser: บันทึก Session
    API->>User: Session พร้อมใช้งาน
```

---

#### 3) GET /check-login-status
ตรวจสอบสถานะ Login แบบ Real-time

**Query Parameters:**
- username: str

**Response:**
```json
{
  "status": "logged_in" | "not_logged_in" | "checking" | "no_session",
  "username": "...",
  "is_logged_in": true/false
}
```

---

#### 4) POST /scrape-videos
ดึงข้อมูลวิดีโอ TikTok ตาม keyword

**Request:** `ScrapeRequest`

**ตัวอย่าง:**
```json
{
  "username": "bon",
  "keywords": ["isuzu", "toyota"],
  "max_results": 10,
  "headless": true
}
```

**Response:**
```json
{
  "status": "success",
  "data": [
    {
      "url": "...",
      "description": "...",
      "author": "...",
      "views": "...",
      "likes": "...",
      "keyword": "isuzu"
    }
  ],
  "keywords_searched": ["isuzu", "toyota"],
  "total_found": 20,
  "total_scraped": 15,
  "skipped_duplicate": 3,
  "skipped_old": 2,
  "keyword_stats": {
    "isuzu": {"found": 10, "scraped": 8},
    "toyota": {"found": 10, "scraped": 7}
  }
}
```

**การทำงาน:**
1. ตรวจสอบ login status
2. โหลด scraped URLs สำหรับ dedup
3. วนลูปตาม keywords:
   - ค้นหา URLs
   - Scrape แต่ละ video (5-10 วินาที/video)
   - เพิ่ม field `keyword` ในแต่ละ video
   - ข้าม duplicate และ old videos
   - พัก 15-30 วินาทีระหว่าง keywords

**Scrape Videos Flow Diagram:**

```mermaid
flowchart TD
    A[POST /scrape-videos] --> B{Login OK?}
    B -->|No| C[Return 401 Error]
    B -->|Yes| D[โหลด scraped URLs]
    
    D --> E[Loop Keywords]
    
    subgraph KEYWORD_LOOP["Loop แต่ละ Keyword"]
        E --> F[ไปหน้า For You]
        F --> G[รอ 10-20 วินาที]
        G --> H[Search keyword]
        H --> I[Scroll เก็บ URLs]
        I --> J[Loop URLs]
        
        subgraph URL_LOOP["Loop แต่ละ URL"]
            J --> K{URL ซ้ำ?}
            K -->|Yes| L[Skip]
            K -->|No| M{วันที่เก่า?}
            M -->|Yes| L
            M -->|No| N[Extract Data]
            N --> O[บันทึก URL]
        end
        
        L --> P{URLs หมด?}
        O --> P
        P -->|No| J
        P -->|Yes| Q[พัก 15-30 วินาที]
    end
    
    Q --> R{Keywords หมด?}
    R -->|No| E
    R -->|Yes| S[Return Response]
```

---

#### 5) POST /warm-session
อุ่นเซสชันเพื่อป้องกัน CAPTCHA

**Query Parameters:**
- username: str
- duration: int (1-10 นาที, default: 2)

**Response:**
```json
{
  "status": "success",
  "duration_minutes": 2,
  "method": "llm_agent" | "fallback",
  "videos_watched": 12,
  "likes_given": 3
}
```

**Session Warming Flow Diagram:**

```mermaid
flowchart TD
    A[POST /warm-session] --> B{LLM Agent พร้อม?}
    B -->|Yes| C[รัน LLM Agent]
    B -->|No| D[ใช้ Fallback]
    
    subgraph LLM_AGENT["LLM Agent Mode"]
        C --> E[จำลองการใช้งานจริง]
        E --> F[เลื่อนดูวิดีโอ]
        F --> G[กด Like บางครั้ง]
    end
    
    subgraph FALLBACK["Fallback Mode"]
        D --> H[กด ArrowDown]
        H --> I[รอ 5-15 วินาที]
        I --> J{Random 30%?}
        J -->|Yes| K[กด L เพื่อ Like]
        J -->|No| L[ข้าม]
        K --> L
    end
    
    G --> M[Return Result]
    L --> N{ครบเวลา?}
    N -->|No| H
    N -->|Yes| M
```

---

#### 6) GET /snapshot/{username}
ถ่ายภาพหน้าจอ browser ของ user

**Response:** PNG image (base64 หรือ binary)

**ใช้เพื่อ:**
- Monitor ว่าบอทกำลังทำอะไร
- Debug CAPTCHA

---

#### 7) GET /sessions
ดูรายการเซสชันที่กำลังทำงาน

**Response:**
```json
{
  "total": 2,
  "sessions": [
    {
      "username": "bon",
      "is_locked": false,
      "idle_seconds": 120
    }
  ]
}
```

---

#### 8) DELETE /close-session/{username}
ปิด session ของผู้ใช้ (ไม่ลบ profile)

---

#### 9) GET /profiles
ดูรายการโปรไฟล์ทั้งหมด

**Response:** `ProfilesListResponse`

---

#### 10) DELETE /delete-full-profile
ปิด session และลบโปรไฟล์ถาวร

**Query Parameters:**
- username: str

---

## 12) Flow การทำงานหลัก

### การ Login
```
1. POST /create-profile-and-login
   ↓
2. Browser เปิด → ผู้ใช้ login ด้วยตัวเอง
   ↓
3. POST /login-confirm
   ↓
4. Session พร้อมใช้งาน
```

### การ Scrape Videos
```
1. POST /scrape-videos
   ↓
2. ตรวจ login status
   ↓
3. Loop ตาม keywords:
   ├── ไปหน้า For You (anti rate-limit)
   ├── รอ 10-20 วินาที
   ├── Search keyword
   ├── Scroll และเก็บ URLs
   ├── Loop ตาม URLs:
   │   ├── ตรวจ dedup → skip ถ้าซ้ำ
   │   ├── Quick check date → skip ถ้าเก่า
   │   ├── Extract data
   │   └── บันทึก scraped URL
   └── พัก 15-30 วินาที
   ↓
4. Return response พร้อม keyword_stats
```

### Janitor Loop
```
ทุก 10 วินาที:
├── ตรวจแต่ละ session
│   ├── idle > timeout และ lock ว่าง?
│   │   └── ปิด session
│   └── log สถานะ
└── repeat
```

## 13) Anti-Detection Techniques

1. **Human-like delays**
   - Random delay 1-3 วินาทีระหว่าง actions
   - Random delay 5-10 วินาทีระหว่าง scrape แต่ละ video
   - Random delay 15-30 วินาทีระหว่าง keywords

2. **Human-like mouse movement**
   - เลื่อนเมาส์แบบ random steps
   - Smooth scrolling

3. **Browser configuration**
   - ใช้ persistent context (เก็บ cookies)
   - Viewport ใหญ่ (1920x1080)
   - ปิด automation flags

4. **Search pattern**
   - ไปหน้า For You ก่อน search
   - รอ 10-20 วินาทีก่อน search
   - ใช้ sort_type=2 สำหรับ "ล่าสุด"

5. **Session warming**
   - LLM Agent จำลองการใช้งานจริง
   - Fallback: ดูวิดีโอ/กด Like ด้วย keyboard

## 14) Dependencies

```python
# Core
fastapi
uvicorn
pydantic
pydantic-settings

# Browser automation
playwright

# Scraping
beautifulsoup4
lxml

# LLM (optional)
groq
browser-use
langchain-openai
```

## 15) การเริ่มต้นใช้งาน

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Install Playwright browsers
playwright install chromium

# 3. สร้าง .env file
cat > .env << EOF
GROQ_API_KEY=your_groq_api_key
API_TOKEN=your_api_token
EOF

# 4. Run API
python tiktok-scrap-api.py

# API จะรันที่ http://localhost:8000
# Swagger UI: http://localhost:8000/docs
```
