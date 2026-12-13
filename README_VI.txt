RUSTUDIO MCP GATEWAY - VERCEL + ANDROID RELAY
============================================

Trong goi nay co:
- api/mcp.js       : MCP endpoint tren Vercel
- api/relay.js     : Relay polling/heartbeat/response endpoints
- api/health.js    : Kiem tra Gateway, Redis va Relay
- lib/             : Xac thuc va Redis helper
- relay.py         : Android/Termux Relay (HTTPS polling)
- mcp_tools.json   : 573 MCP tool definitions goc

KIEN TRUC
---------
AI Client --HTTPS--> Vercel /api/mcp
                          |
                          +--> Upstash Redis queue
                                   ^
                                   | HTTPS polling
                              Android relay
                                   |
                                   +--> Rustudio MCP Bridge tren localhost

Khong can WebSocket cho ban nay. Relay goi Vercel qua HTTPS va polling Redis queue.
Token Rustudio chi nam tren Android va chi duoc gui toi 127.0.0.1:44755/mcp.

PHAN 1 - DEPLOY TREN VERCEL
---------------------------
1. Tao project Vercel moi tu thu muc nay (Vercel CLI hoac Git repository).
2. Them Upstash Redis database/integration cho project.
3. Trong Project Settings > Environment Variables, them:

   MCP_ACCESS_TOKEN          = mot chuoi bi mat dai, ngau nhien
   RELAY_ACCESS_TOKEN        = mot chuoi khac, dai va ngau nhien
   UPSTASH_REDIS_REST_URL    = REST URL trong Upstash
   UPSTASH_REDIS_REST_TOKEN  = REST token trong Upstash
   ENABLE_TOOL_CALLS         = 0
   MCP_REQUEST_TIMEOUT_MS   = 45000

MCP_ACCESS_TOKEN va RELAY_ACCESS_TOKEN phai khac nhau. Khong dung lai Rustudio token.
Khong dua bat ky token nao vao source code, README, Git hoac file ZIP.
4. Redeploy sau khi them Environment Variables.

Lenh deploy bang Termux (sau khi giai nen va cai Node.js/npm):
   npm install
   npx vercel login
   npx vercel link
   npx vercel --prod

Neu dung GitHub, day nguyen thu muc project len repository rieng roi Import Project tren Vercel.

PHAN 2 - KIEM TRA
-----------------
Sau khi deploy, URL co dang:
   https://TEN-PROJECT.vercel.app/api/health
   https://TEN-PROJECT.vercel.app/api/mcp

Health se hien tools_loaded = 573, redis_ready = true.
relay_connected se thanh true khi Android Relay heartbeat thanh cong.

PHAN 3 - CHAY ANDROID RELAY
---------------------------
Tren Termux, dat VERCEL_BASE_URL la domain Vercel cua ban:

   python -m pip install -r requirements.txt
   VERCEL_BASE_URL=https://TEN-PROJECT.vercel.app python relay.py

Chuong trinh hoi 2 token:
- Vercel Relay Access Token: gia tri RELAY_ACCESS_TOKEN
- Rustudio Bearer Token: token Rustudio hien tai

Rustudio Bridge phai dang chay tren dien thoai tai:
   http://127.0.0.1:44755/mcp

Neu endpoint localhost cua Rustudio khac, dat RUSTUDIO_MCP_URL truoc khi chay.

PHAN 4 - KET NOI AI CLIENT
--------------------------
MCP URL:
   https://TEN-PROJECT.vercel.app/api/mcp

Authorization:
   Bearer <MCP_ACCESS_TOKEN>

Dung MCP Streamable HTTP. Khong mo endpoint /api/mcp bang trinh duyet de test; GET co the tra 405. Hay dung MCP Client gui POST JSON-RPC.

BAO MAT / BAT THUC THI
----------------------
- ENABLE_TOOL_CALLS mac dinh = 0. tools/list van tra ve du 573 cong cu.
- Chi chuyen ENABLE_TOOL_CALLS=1 sau khi da deploy HTTPS, them Upstash Redis, Relay online, va xac minh dung 2 token rieng.
- Rustudio token KHONG duoc tao tren Vercel; no duoc giu tai Termux va Relay chi gui no den localhost.
- Khong chia se MCP_ACCESS_TOKEN, RELAY_ACCESS_TOKEN, UPSTASH_REDIS_REST_TOKEN hoac Rustudio token.
- Neu tung lo token, revoke/rotate token do.

GIOI HAN
--------
- Day la HTTP polling qua Redis, khong phai WebSocket; cach nay tranh phu thuoc vao bo nho tam cua mot Vercel Function instance.
- Hobby/Free Function co thoi gian xu ly gioi han. Tool qua lau co the timeout; chia nho thao tac lon.
- ZIP chua deploy len tai khoan Vercel cua ban. Can tao Upstash Redis va them Environment Variables truoc khi chay thuc te.
