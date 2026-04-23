# 程式碼審查自動化應用程式 設計文件（MVP・僅限本地端・TDD）
 
## 1. 目標
 
* 頁面：首頁（模式選擇）／程式碼審查／Bug 診斷（使用 Bootstrap 實作最小化 UI）
* 伺服器：Flask（Jinja2 模板）
* AI：Gemini（google-genai 官方 SDK，模型 `gemini-2.5-flash`）
* 必要功能：
 
  1. 程式碼審查（等級：初學者／中級／高級，審查面向切換）
  2. Bug 修正輔助（問題點／修正步驟／修正後的程式碼／預防對策）
  3. 結果的清晰呈現
  4. API 金鑰管理（`GEMINI_API_KEY` 環境變數）
  5. 基本錯誤處理
  6. 速率限制（每分鐘 10 次）
 
---
 
## 2. 技術堆疊 / 套件
 
* Python 3.11 建議（支援 3.9+）
* Flask 3.x / Jinja2
* Bootstrap 5（CDN）
* google-genai（官方 SDK）**※建議採用簡單實作：不使用進階設定功能，僅使用基本 API**
* python-dotenv（本地端讀取 `.env`）
* flask-limiter（速率限制）
* pytest / pytest-flask / coverage / flake8
 
### requirements.txt
 
```
Flask==3.0.3
python-dotenv==1.0.1
flask-limiter==3.8.0
google-genai==0.3.0
pytest==8.3.2
pytest-flask==1.3.0
coverage==7.6.1
flake8==7.1.1
```
 
### 簡化原則（實作經驗）
 
**MVP 思維**：重視可靠性，而非複雜性
- **從最小可運作狀態**開始
- **只使用實際存在的功能**（必須確認 SDK 的實際內容）
- **直觀的 API 設計**（避免過於技術性的命名）
- 不預設不存在的功能（例如：ThinkingConfig）
- 不過度增加設定參數
- 不採用理想但未經驗證的實作
 
**設計→實作的原則**：
1. 確認 SDK 文件的實際內容
2. 以最小化的 API 呼叫確認運作
3. 視需要追加功能
4. 最後再考慮複雜性
 
---
 
## 3. 目錄結構
 
```
project_root/
├─ app/
│  ├─ __init__.py            # create_app(), limiter, error handlers
│  ├─ routes_web.py          # 頁面路由（SSR）
│  ├─ routes_api.py          # API 路由（/api/*）
│  ├─ services/
│  │   ├─ gemini_client.py   # Gemini SDK 呼叫
│  │   └─ review_logic.py    # Prompt 生成／輸出解析（純函數）
│  ├─ domain/
│  │   └─ models.py          # dataclass 輸入輸出模型
│  ├─ templates/
│  │   ├─ base.html
│  │   ├─ index.html         # 首頁
│  │   ├─ review.html        # 程式碼審查頁面
│  │   └─ bugfix.html        # Bug 診斷頁面
│  └─ static/
│      ├─ css/style.css
│      └─ js/main.js
├─ tests/
│  ├─ conftest.py
│  ├─ test_routes_web.py
│  ├─ test_routes_api.py
│  ├─ test_review_logic.py
│  └─ test_gemini_client.py
├─ .env.example              # GEMINI_API_KEY=（保持空白後提交）
├─ .gitignore
├─ run.py                    # 本地端啟動
└─ README.md
```
 
---
 
## 4. 頁面／UI 方針（Bootstrap）
 
* 由共用 Header（導覽列）、Container、Card 組成。
* 色彩方案盡可能將需求顏色透過 style.css 覆寫至 Bootstrap。
 
  * 主色：#4A90E2、強調色（成功）：#5CB85C、錯誤：#D9534F
* 首頁：中央 Card 搭配 2 個按鈕（審查／Bug 診斷）
* 審查頁：程式碼輸入區、單選按鈕（等級）、切換開關（審查面向）→「執行審查」
* Bug 診斷頁：左側（程式碼・錯誤訊息）／右側（結果 Card）→「分析問題」
* 載入中：Overlay + Spinner（Bootstrap spinner）
* 提示：使用 `alert-danger` / `alert-success`
 
---
 
## 5. API 規格（JSON）
 
### 共通
 
* Base path: `/api`
* Header：`Content-Type: application/json`
* 速率限制：每分鐘 10 次（超過時回傳 429 標準錯誤）
* 錯誤格式：
 
```json
{ "error": { "code": "ERROR_CODE", "message": "說明" } }
```
 
### 5.1 POST `/api/review`
 
**Request**
 
```json
{
  "code": "string",                                 // 必填
  "level": "basic" | "detailed" | "expert",        // 必填（從 beginner/intermediate/advanced 更名）
  "aspects": ["quality", "security", "performance", "maintainability", "readability", "testing"], // 必填（陣列格式）
  "context": "string"                               // 選填（附加資訊・背景說明）
}
```
 
**實作注意事項**：aspects 以陣列接收，在 ReviewRequest domain 物件中會轉換成字典格式（aspect: True）。
 
**Response**
 
**重要：API 回應結構（初階工程師必讀）**
 
所有 API 皆回傳統一的回應結構：
 
**成功時的回應結構：**
```json
{
  "success": true,
  "data": {
    "raw_response": "Gemini API 的原始回應（直接顯示）",
    "review_text": "為相容性而保留的別名（內容與 raw_response 相同）"
  },
  "message": "程式碼審查已完成。"
}
```
 
**錯誤時的回應結構：**
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "錯誤訊息"
  }
}
```
 
**前端實作注意事項：**
- 存取成功資料：`result.data.raw_response` 或 `result.data.review_text`
- 存取錯誤訊息：`result.error.message`
- **錯誤寫法**：`result.raw_response`（直接存取）
- **正確寫法**：`result.data.raw_response`（巢狀結構）
 
### 5.2 POST `/api/bugfix`
 
**Request**
 
```json
{
  "code": "string",            // 必填
  "symptoms": "string",        // 必填（發生的問題・症狀）
  "error_message": "string",   // 選填（具體的錯誤訊息）
  "environment": "string",     // 選填（執行環境・程式語言）
  "context": "string"          // 選填（附加資訊・背景說明）
}
```
 
**實作注意事項**：API 接收多個欄位，整合後傳遞至 BugfixRequest domain 物件的 error_message。
 
**Response**
 
**統一的回應結構（與 review 相同）：**
```json
{
  "success": true,
  "data": {
    "raw_response": "Gemini API 的原始回應（直接顯示）",
    "bugfix_text": "為相容性而保留的別名（內容與 raw_response 相同）"
  },
  "message": "Bug 診斷已完成。"
}
```
 
**前端實作注意事項：**
- 存取成功資料：`result.data.raw_response` 或 `result.data.bugfix_text`
- **錯誤寫法**：`result.raw_response`（直接存取）
- **正確寫法**：`result.data.raw_response`（巢狀結構）
 
### 5.3 錯誤處理設計
 
**實作中發現的重要模式**：
 
#### HTTP 狀態碼體系
- **400 Bad Request**：驗證錯誤（必填欄位缺失、格式不正確等）
- **429 Too Many Requests**：超過速率限制（每分鐘 10 次）
- **503 Service Unavailable**：AI_SERVICE_ERROR（Gemini API 問題）
- **500 Internal Server Error**：系統錯誤
 
#### 分層錯誤處理
1. **JSON 驗證**：Content-Type、JSON 格式、必填欄位
2. **Domain 驗證**：程式碼長度限制、等級選擇、面向選擇
3. **AI 呼叫錯誤**：Gemini API 連線問題、回應解析錯誤
4. **系統錯誤**：非預期的例外
 
#### 錯誤回應格式
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR" | "RATE_LIMIT_EXCEEDED" | "AI_SERVICE_ERROR" | "INTERNAL_SERVER_ERROR",
    "message": "錯誤訊息"
  }
}
```
 
### 5.4 附加端點
 
**GET `/api/health`**：健康狀態檢查
**GET `/api/info`**：API 資訊
 
---
 
## 6. Domain 模型（`app/domain/models.py`）
 
```python
from dataclasses import dataclass
from typing import List, Optional, Dict
 
@dataclass
class ReviewRequest:
    code: str
    level: str
    aspects: Dict[str, bool]
 
@dataclass
class Finding:
    aspect: str
    title: str
    detail: str
 
@dataclass
class Suggestion:
    title: str
    code: Optional[str] = None
 
@dataclass
class ReviewResult:
    summary: str
    findings: List[Finding]
    suggestions: List[Suggestion]
 
@dataclass
class BugfixRequest:
    code: str
    error_message: str
 
@dataclass
class Issue:
    location: str
    cause: str
    explain: str
 
@dataclass
class BugfixResult:
    issues: List[Issue]
    fix_steps: List[str]
    fixed_code: str
    prevention_tips: List[str]
```
 
---
 
## 7. 邏輯層（`app/services/review_logic.py`）
 
* Prompt 生成與輸出解析採用**純函數**，以利測試。
 
```python
from app.domain.models import (
    ReviewRequest, ReviewResult, Finding, Suggestion,
    BugfixRequest, BugfixResult
)
 
LEVEL_TEXT = {
    "beginner": "請避免使用專業術語，並詳細說明。",
    "intermediate": "請適度使用專業術語，有效率地說明重點。",
    "advanced": "請僅輸出簡潔精確的指摘。"
}
 
def build_review_prompt(req: ReviewRequest) -> str:
    selected = [k for k, v in req.aspects.items() if v]
    aspects_str = ", ".join(selected) if selected else "best_practices"
    return f"""
你是一位資深程式碼審查員。
審查等級: {req.level}（{LEVEL_TEXT.get(req.level, '')}）
審查面向: {aspects_str}
待審查程式碼:
```
 
{req.code}
 
```
輸出格式:
1) 整體概述（1～2 句）
2) 指摘事項（附面向的條列式）
3) 改善建議（必要時附程式碼範例）
"""
 
def parse_review_output(text: str) -> ReviewResult:
    s = text.strip()
    summary = s.splitlines()[0][:200] if s else "解析結果為空。"
    findings = [
        Finding(aspect="general",
                title=line.strip("-• ").split("：")[0],
                detail=line.strip())
        for line in s.splitlines() if line.strip().startswith(("-", "•"))
    ]
    suggestions: list[Suggestion] = []
    return ReviewResult(summary=summary, findings=findings, suggestions=suggestions)
 
def build_bugfix_prompt(req: BugfixRequest) -> str:
    return f"""
你是一位經驗豐富的除錯專家。請分析以下程式碼與錯誤。
程式碼:
```
 
{req.code}
 
```
錯誤訊息:
```
 
{req.error\_message}
 
```
輸出格式:
1) 問題點識別（條列式：位置／原因／說明）
2) 修正步驟（逐步說明）
3) 修正後的程式碼（程式碼區塊）
4) 預防對策（條列式）
"""
 
def parse_bugfix_output(text: str) -> BugfixResult:
    # MVP 階段暫時將全文儲存至 fixed_code（未來強化）
    return BugfixResult(issues=[], fix_steps=[], fixed_code=text, prevention_tips=[])
```
 
---
 
## 8. Gemini 客戶端（`app/services/gemini_client.py`）
 
* 使用官方 SDK（`google-genai`），API 金鑰由 SDK 自動從環境變數取得。
* 為優先考量速度與成本，預設將 **thinking\_budget=0**。
 
```python
import os
from google import genai
from google.genai import types
 
DEFAULT_MODEL = os.getenv("GEMINI_MODEL", "gemini-2.5-flash")
 
class GeminiClient:
    def __init__(self, model: str | None = None):
        # 簡單實作：刪除不必要的參數
        self.model = model or DEFAULT_MODEL
        if not os.getenv("GEMINI_API_KEY"):
            raise RuntimeError("環境變數 GEMINI_API_KEY 尚未設定。")
        self._client = genai.Client()  # API 金鑰自動從環境變數取得
 
    def generate(self, prompt: str) -> str:
        # 簡單實作：不使用進階設定，僅使用基本 API
        resp = self._client.models.generate_content(
            model=self.model,
            contents=prompt,
        )
        return resp.text or ""
```
 
---
 
## 9. 應用程式建立（`app/__init__.py`）
 
```python
from flask import Flask, jsonify
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address
 
def create_app():
    app = Flask(__name__)
 
    limiter = Limiter(get_remote_address, app=app, default_limits=["10 per minute"])
 
    @app.errorhandler(429)
    def ratelimit_handler(e):
        return jsonify(error={"code": "RATE_LIMIT", "message": "Too many requests"}), 429
 
    from .routes_web import web
    from .routes_api import api
    app.register_blueprint(web)
    app.register_blueprint(api, url_prefix="/api")
    return app
```
 
**實作注意事項**：Blueprint 名稱設為 web/api，Limiter 儲存為 app.limiter。
 
---
 
## 10. 頁面路由（`app/routes_web.py`）
 
```python
from flask import Blueprint, render_template
 
web_bp = Blueprint("web", __name__)
 
@web_bp.get("/")
def index():
    return render_template("index.html")
 
@web_bp.get("/review")
def review_page():
    return render_template("review.html")
 
@web_bp.get("/bugfix")
def bugfix_page():
    return render_template("bugfix.html")
```
 
---
 
## 11. API 路由（`app/routes_api.py`）
 
**重要實作注意事項（初階工程師必讀）**
 
### Import 策略
API 路由中**必須使用絕對 import**。相對 import 在透過 `run.py` 執行時，會導致 `attempted relative import beyond top-level package` 錯誤。
 
### 統一回應結構
**必要條件**：所有 API 端點必須回傳統一的回應結構：
 
**成功時：**
```python
return jsonify({
    'success': True,
    'data': {
        'raw_response': raw_response,
        'review_text': raw_response  # 或 'bugfix_text': raw_response
    },
    'message': '處理已完成。'
}), 200
```
 
**錯誤時：**
```python
return jsonify({
    'success': False,
    'error': {
        'code': 'ERROR_CODE',
        'message': '錯誤訊息'
    }
}), status_code
```
 
### 必要的驗證步驟
1. 使用 curl 進行 API 單元測試
2. **重要**：在瀏覽器中進行實際表單提交測試
3. 確認回應結構（開發者工具的 Network 頁籤）
 
### 實作範例：正確的回應生成模式
 
```python
@api.route('/review', methods=['POST'])
def review_code():
    try:
        # 驗證・處理...
        raw_response = gemini_client.generate(prompt)
 
        # 正確的統一回應結構
        result_data = {
            'raw_response': raw_response,
            'review_text': raw_response  # 為相容性保留
        }
 
        return create_success_response(
            data=result_data,
            message='程式碼審查已完成。'
        )
    except Exception as e:
        # 正確的統一錯誤回應
        return create_error_response(
            message='AI 分析服務發生問題。',
            code='AI_SERVICE_ERROR',
            status_code=503
        )
```
 
**重要**：使用 `create_success_response()` 與 `create_error_response()` 輔助函數，確保所有 API 保持統一的結構。
 
```python
# 正確：絕對 import（必要）
from flask import Blueprint, request, jsonify
from app.domain.models import ReviewRequest, BugfixRequest
from app.services.gemini_client import GeminiClient
from app.services.review_logic import (
    build_review_prompt, parse_review_output,
    build_bugfix_prompt, parse_bugfix_output
)
 
# 錯誤：相對 import（執行時錯誤的原因）
# from ..domain.models import ReviewRequest, BugfixRequest
# from ..services.gemini_client import GeminiClient
 
api_bp = Blueprint("api", __name__)
 
def _json_error(code, message, status=400):
    return jsonify(error={"code": code, "message": message}), status
 
@api_bp.post("/review")
def review_api():
    data = request.get_json(silent=True) or {}
    code = (data.get("code") or "").strip()
    level = (data.get("level") or "beginner").strip()
    aspects = data.get("aspects") or {"best_practices": True}
 
    if not code:
        return _json_error("BAD_REQUEST", "code is required")
    if level not in ("beginner", "intermediate", "advanced"):
        return _json_error("BAD_REQUEST", "level is invalid")
 
    try:
        req = ReviewRequest(code=code, level=level, aspects=aspects)
        prompt = build_review_prompt(req)
        text = GeminiClient().generate(prompt)
        result = parse_review_output(text)
        return jsonify(
            summary=result.summary,
            findings=[f.__dict__ for f in result.findings],
            suggestions=[s.__dict__ for s in result.suggestions],
        )
    except RuntimeError as e:
        return _json_error("CONFIG_ERROR", str(e), 500)
    except Exception:
        return _json_error("BACKEND_ERROR", "AI backend error", 500)
 
@api_bp.post("/bugfix")
def bugfix_api():
    data = request.get_json(silent=True) or {}
    code = (data.get("code") or "").strip()
    msg = (data.get("error_message") or "").strip()
 
    if not code or not msg:
        return _json_error("BAD_REQUEST", "code and error_message are required")
 
    try:
        req = BugfixRequest(code=code, error_message=msg)
        prompt = build_bugfix_prompt(req)
        text = GeminiClient().generate(prompt)
        result = parse_bugfix_output(text)
        return jsonify(
            issues=[i.__dict__ for i in result.issues],
            fix_steps=result.fix_steps,
            fixed_code=result.fixed_code,
            prevention_tips=result.prevention_tips,
        )
    except RuntimeError as e:
        return _json_error("CONFIG_ERROR", str(e), 500)
    except Exception:
        return _json_error("BACKEND_ERROR", "AI backend error", 500)
```
 
---
 
## 12. 模板骨架
 
* `base.html`：Bootstrap 5 CDN、共用導覽列、Container、載入 `main.js`
* `index.html`：中央 Card + 2 個按鈕（「程式碼審查」「Bug 診斷」）
* `review.html`：
 
  * `textarea[name="code"]`
  * 等級（單選按鈕：beginner/intermediate/advanced）
  * 審查面向（切換開關：security/performance/readability/maintainability/best\_practices）
  * 「執行審查」→ 以 `fetch` 呼叫 `/api/review`
  * 結果 Card：summary / findings / suggestions
* `bugfix.html`：
 
  * 左側：`textarea[name="code"]`、`textarea[name="symptoms"]` + 選填輸入欄位
  * 右側：初始訊息 → 結果 Card
  * 「開始診斷」→ 以 `fetch` 呼叫 `/api/bugfix`
 
**重要：模板實作的統一模式（初階工程師必讀）**
 
所有頁面必須使用以下統一模式：
 
1. **JavaScript 整合**：在 `{% block scripts %}` 內實作專屬處理邏輯
2. **API 呼叫**：採用 `postJSON('/api/endpoint', requestData)` 模式
3. **回應處理**：以 `result.data?.raw_response` 存取巢狀結構
4. **狀態管理**：遵循 `hideAllStates()` → `showLoading()` → `showResult()` 流程
5. **錯誤處理**：以 `showError()` 顯示錯誤
 
**錯誤模式**：假回應、`simulateApiCall()`、遺留未完成的階段性實作
**正確模式**：實際的 API 整合、統一的回應處理、完整的實作
 
---
 
## 13. 前端 JS（`static/js/main.js`）重點
 
**重要：前端實作模式（初階工程師必讀）**
 
### 基本結構
* 以 `postJSON(url, body)` 輔助函數執行 `fetch` POST
* 送出時顯示載入中（Overlay + Spinner）
* 成功時：建立並替換結果 Card
* 失敗時：以 `alert-danger` 顯示 `error.message`
* 基本上使用 **innerText** 而非 innerHTML 來避免 XSS（程式碼區塊使用 `textContent`）
 
### API 回應處理的正確模式
 
**錯誤的實作：**
```javascript
// 直接存取 API 成功回應（這樣無法正常運作）
const reviewText = result.raw_response || '錯誤';
 
// 直接存取 API 失敗回應（這樣無法正常運作）
const errorMessage = result.message || '錯誤';
```
 
**正確的實作：**
```javascript
// API 成功回應：存取巢狀的 data 結構
const reviewText = result.data?.raw_response || result.data?.review_text || '無法取得結果。';
 
// API 失敗回應：存取巢狀的 error 結構
const errorMessage = result.error?.message || result.message || '發生錯誤。';
```
 
### 運作確認需求
* 完成 API 整合後，必須在瀏覽器中確認實際運作
* 僅透過 curl 確認 API 運作並不充分（需確認回應結構）
* 測試錯誤案例：驗證錯誤、AI 服務錯誤、網路錯誤
 
### 階段性實作的重要注意事項
 
**問題案例**：Bug 診斷頁面出現「無法取得 Bug 診斷結果」錯誤
 
**原因**：階段性實作中遺留的暫時程式碼，實際 API 整合尚未完成
 
**對策模式**：
1. **徹底完整實作**：假回應或 `simulateApiCall()` 等暫時性程式碼必須完全刪除
2. **統一的 API 整合**：所有頁面使用相同的回應處理模式
3. **確認階段完成**：每個階段完成時，確認所有功能的運作情況
4. **殘留程式碼檢查**：確認是否有被注解掉的 API 呼叫
 
**實作完成的判定基準**：
- 已實作實際的 API 呼叫（`postJSON('/api/endpoint', data)`）
- 回應處理已統一（`result.data?.raw_response`）
- 暫時程式碼已完全刪除
- 已在瀏覽器中完成端對端的運作確認
 
---
 
## 14. 驗證／安全性
 
* 伺服器端必要檢查（空字串、等級值）
* 輸入長度上限（例：程式碼與錯誤訊息各約 20,000 字元）
* 顯示時進行跳脫處理（Jinja 預設跳脫，JS 使用 textContent）
* API 金鑰僅在伺服器端使用（不對客戶端暴露）
 
---
 
## 15. 速率限制
 
* `/api/*` 全體限制每分鐘 10 次
* 回傳 429 時：`{ "error": { "code": "RATE_LIMIT", "message": "Too many requests" } }`
 
---
 
## 16. 測試（TDD 步驟與範例）
 
### 進行方式
 
1. 頁面路由存在測試（GET 200）
2. API 400 系列（驗證）測試
3. 邏輯的單元測試（Prompt 生成／解析）
4. GeminiClient 前提測試（未設定 API 金鑰 → 例外）
5. API 的整合測試（mock GeminiClient.generate）
 
### tests/conftest.py
 
```python
import pytest
from app import create_app
 
@pytest.fixture
def app():
    app = create_app()
    app.config.update(TESTING=True)
    return app
 
@pytest.fixture
def client(app):
    return app.test_client()
```
 
### tests/test\_routes\_web.py
 
```python
def test_pages_exist(client):
    for path in ("/", "/review", "/bugfix"):
        res = client.get(path)
        assert res.status_code == 200
```
 
### tests/test\_routes\_api.py
 
```python
def test_review_bad_request(client):
    res = client.post("/api/review", json={})
    assert res.status_code == 400
    assert res.get_json()["error"]["code"] == "BAD_REQUEST"
 
def test_review_ok_with_mock(client, monkeypatch, monkeypatch as mp):
    from app.services.gemini_client import GeminiClient
    mp.setenv("GEMINI_API_KEY", "x")  # 需要金鑰
    def fake_generate(self, prompt):
        return "概述\n- 指摘 A\n- 指摘 B\n"
    mp.setattr(GeminiClient, "generate", fake_generate)
 
    payload = {"code": "print('hi')", "level": "beginner", "aspects": {"best_practices": True}}
    res = client.post("/api/review", json=payload)
    data = res.get_json()
    assert res.status_code == 200
    assert data["summary"].startswith("概述")
    assert len(data["findings"]) >= 2
```
 
### tests/test\_review\_logic.py
 
```python
from app.domain.models import ReviewRequest, BugfixRequest
from app.services.review_logic import (
    build_review_prompt, parse_review_output,
    build_bugfix_prompt, parse_bugfix_output
)
 
def test_build_review_prompt_contains_level_aspects():
    req = ReviewRequest(code="x=1", level="beginner", aspects={"best_practices": True})
    p = build_review_prompt(req)
    assert "beginner" in p and "best_practices" in p and "x=1" in p
 
def test_parse_review_output_bullets():
    text = "概述\n- 關於 A\n- 關於 B\n"
    r = parse_review_output(text)
    assert r.summary.startswith("概述")
    assert len(r.findings) == 2
 
def test_build_bugfix_prompt_contains_error():
    b = BugfixRequest(code="x", error_message="TypeError")
    p = build_bugfix_prompt(b)
    assert "TypeError" in p
 
def test_parse_bugfix_output_simple():
    t = "fixed code"
    r = parse_bugfix_output(t)
    assert "fixed" in r.fixed_code
```
 
### tests/test\_gemini\_client.py
 
```python
import pytest
from app.services.gemini_client import GeminiClient
 
def test_gemini_client_requires_key(monkeypatch):
    monkeypatch.delenv("GEMINI_API_KEY", raising=False)
    with pytest.raises(RuntimeError):
        GeminiClient()
```
 
---
 
## 17. 設定／啟動
 
```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
source .venv/bin/activate
 
pip install -r requirements.txt
cp .env.example .env
# 開啟 .env，設定 GEMINI_API_KEY=<取得的金鑰>
 
pytest -q
python run.py
```
 
`run.py`
 
```python
from app import create_app
app = create_app()
if __name__ == "__main__":
    app.run(debug=True)
```
 
---
 
## 18. 程式碼規範（重點）
 
* 函數遵循單一職責原則（分離 HTTP・Prompt 生成・解析・外部呼叫）
* 變數／函數使用 snake_case，類別使用 PascalCase
* 注解以「為什麼」為主（「做什麼」由程式碼本身清楚表達）
