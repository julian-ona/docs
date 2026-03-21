# WebSocket Signals API

Endpoint WebSocket nhận **tín hiệu giao dịch real-time** (LONG / CLOSE) từ LLM. Client kết nối một lần và nhận mọi signal khi có.

---

## 1. Kết nối

### URL

```
wss://api.aifinancebot.vn/ws/signals
```

(Development có thể dùng `ws://localhost:8000/ws/signals`.)

### Xác thực (API key)


```
wss://api.aifinancebot.vn/ws/signals?api_key=<your-api-key>
```

- **Không truyền** hoặc **sai key** → server đóng kết nối với code `4401`, reason `"Invalid or missing API key"`.
- **Đúng key** → kết nối được chấp nhận và nhận signal + ping.

**Lưu ý:** Luôn dùng `encodeURIComponent(apiKey)` khi ghép vào URL để tránh lỗi với ký tự đặc biệt.

---

## 2. Message từ server → client

Tất cả message là **JSON**. Phân biệt theo field `type`.

### 2.1. Keepalive – `ping`

Server gửi định kỳ (~30 giây) để giữ kết nối.

```json
{
  "type": "ping"
}
```

Client có thể bỏ qua hoặc dùng để kiểm tra kết nối còn sống.

---

### 2.2. Tín hiệu LONG

Gửi khi LLM quyết định vào lệnh LONG.

```json
{
  "type": "signal",
  "action": "LONG",
  "symbol": "BTC/USDT",
  "price": 97250.5,
  "stop_loss": 96100.0,
  "take_profit": 98400.0,
  "time": "16/03/2025 17:45"
}
```

| Field       | Kiểu   | Mô tả                |
|------------|--------|------------------------|
| `type`     | string | `"signal"`             |
| `action`   | string | `"LONG"`               |
| `symbol`   | string | Cặp giao dịch          |
| `price`    | number | Giá vào lệnh (entry)   |
| `stop_loss`| number | Giá cắt lỗ             |
| `take_profit` | number | Giá chốt lời        |
| `time`     | string | Thời điểm (đã format)  |

---

### 2.3. Tín hiệu CLOSE

Gửi khi LLM quyết định đóng lệnh.

```json
{
  "type": "signal",
  "action": "CLOSE",
  "symbol": "BTC/USDT",
  "exit_price": 98100.0,
  "entry_price": 97250.5,
  "pnl_amount": 849.5,
  "pnl_percent": 0.87,
  "time": "2026-03-21 16:28:17"
}
```

| Field         | Kiểu   | Mô tả                    |
|---------------|--------|----------------------------|
| `type`        | string | `"signal"`                 |
| `action`      | string | `"CLOSE"`                  |
| `symbol`      | string | Cặp giao dịch              |
| `exit_price`  | number | Giá đóng lệnh              |
| `entry_price` | number | Giá vào lệnh (trước đó)    |
| `pnl_amount`  | number | Lợi nhuận/thua lỗ (số tiền)|
| `pnl_percent`| number | Lợi nhuận/thua lỗ (%)      |
| `time`        | string | Thời điểm đóng (đã format)|

---

## 3. Đóng kết nối (Close codes)

| Code  | Ý nghĩa                          |
|-------|-----------------------------------|
| 4401  | Invalid or missing API key        |
| 1008  | Rate limit exceeded               |
| 1000  | Đóng bình thường (client/server)  |


---

## 4. Ví dụ

### JavaScript (browser / Node với `ws`)

```javascript
const host = 'wss://api.aifinancebot.vn';
const apiKey = 'your-api-key'; // bỏ qua nếu server không bật API key

const url = `${host}/ws/signals?api_key=${encodeURIComponent(apiKey)}`;

const ws = new WebSocket(url);

ws.onopen = () => {
  console.log('Connected to signals');
};

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  if (msg.type === 'ping') {
    return;
  }
  if (msg.type === 'signal') {
    if (msg.action === 'LONG') {
      console.log('LONG', msg.symbol, msg.price, msg.stop_loss, msg.take_profit);
    } else if (msg.action === 'CLOSE') {
      console.log('CLOSE', msg.symbol, msg.exit_price, msg.pnl_percent);
    }
  }
};

ws.onclose = (event) => {
  console.log('Closed', event.code, event.reason);
  if (event.code === 4401) {
    console.error('Invalid or missing API key');
  }
};

ws.onerror = (err) => console.error('WebSocket error', err);
```

### Python

```python
import asyncio
import json
import os
from urllib.parse import quote

# pip install websockets
import websockets

async def consume_signals():
    host = "wss://api.aifinancebot.vn"
    api_key = os.environ.get("WEBSOCKET_SIGNALS_API_KEY", "")
    path = f"/ws/signals?api_key={quote(api_key, safe='')}"
    uri = f"{host}{path}"

    async with websockets.connect(uri) as ws:
        async for raw in ws:
            msg = json.loads(raw)
            if msg.get("type") == "ping":
                continue
            if msg.get("type") == "signal":
                action = msg.get("action")
                if action == "LONG":
                    print("LONG", msg.get("symbol"), msg.get("price"))
                elif action == "CLOSE":
                    print("CLOSE", msg.get("symbol"), msg.get("pnl_percent"))

asyncio.run(consume_signals())
```

---

## 5. Reconnect và best practices

- **Reconnect:** Khi `onclose` (trừ khi đóng chủ động), client nên reconnect với backoff (ví dụ 1s, 2s, 5s, max 30s).
- **API key:** Không hardcode trong source; dùng biến môi trường hoặc config bảo mật.
- **Chỉ nhận:** Endpoint này chỉ gửi message từ server; client không cần gửi gì (có thể bỏ qua mọi frame gửi đi ngoài ping/pong nếu thư viện tự xử lý).

---

## 6. Staging – test WebSocket (tùy chọn)

Dùng để **test client** mà không phụ thuộc LLM/Mongo có ra signal hay không.

1. Trên **server staging**, set trong `.env`:
   - `ENABLE_STAGING_SIGNAL_TEST=true`
   - (tùy chọn) `STAGING_SIGNAL_TEST_INTERVAL_SECONDS=300` — mặc định 5 phút một lần.
2. **URL** (cùng quy tắc `api_key` như `/ws/signals`):

   `wss://<staging-host>/ws/signals/staging?api_key=<your-api-key>`

3. Payload LONG/CLOSE **giống production**, thêm field **`"staging_test": true`** để app có thể bỏ qua hoặc hiển thị badge test.

