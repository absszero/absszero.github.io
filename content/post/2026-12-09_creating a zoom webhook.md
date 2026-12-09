---
title: Creating a Zoom Webhook
date: 2026-12-09T19:07:32+08:00
draft: false
keywords: ["Zoom", "Webhook"]
---

長期以來偶有老師進錯會議室或者未進入會議室的情況。而營運端很難直接察覺到這件事情。但藉由 Zoom Webhook 可以有效的發現這件事情，並且快速地做出相應處理。

# 註冊與啟用 Event **Subscriptions**

首先從 https://marketplace.zoom.us 透過既有的 app 或新註冊的 app 啟用 **`Event Subscriptions`**，同時注意這邊的 `Token` 保留下來，後續會用到。

![Event Subscriptions](</2026-12-09_creating a zoom webhook/Screenshot 2026-09-21 at 09.32.09.png>)

接著透過 `Add Event Subscription` 添加一個新的事件訂閱。然後我們需要一個後端網址接收事件。

![Add Event Subscription](</2026-12-09_creating a zoom webhook/Screenshot 2026-09-21 at 09.43.44.png>)

在 `Add Events` 的環節，勾選進入跟離開會議室的事件通知。當然，官方還提供相當豐富的事件類型，包括會議室的建立、修改、刪除等等。

![Add Events](</2026-12-09_creating a zoom webhook/Screenshot 2026-09-21 at 09.42.13.png>)

# 驗證後端網址

按照 **Validate your webhook endpoint** 的說明，當我們點選 `Validate` 的時候，Zoom 會進行 challenge-response check (CRC) 的驗證。

根據 **Implement the challenge-response check flow** 的描述，我們會收到一個 json 請求內容為下

```json
{
  "payload": {
    "plainToken": "qgg8vlvZRS6UYooatFL8Aw"
  },
  "event_ts": 1654503849680,
  "event": "endpoint.url_validation"
}

```

event 固定為 endpoint.url_validation，然後接著將 payload.plainToken 透過 HMAC SHA-256 雜湊，雜湊的 slat 使用上面提到的 token 進行。最後回覆一個如下的格式內容，並且以 http code 200 或 204 進行回覆。

```json
{
  "plainToken": "qgg8vlvZRS6UYooatFL8Aw",
  "encryptedToken": "23a89b634c017e5364a1c8d9c8ea909b60dd5599e2bb04bb1558d9c3a121faa5"
}
```

Zoom 會在接下來每 72 小時，重複驗證該網址，如果無法通過會在信箱收到通知。如果失敗太多次。那這次的事件訂閱會自動停用。

(不知道是不是 Bug, 實際測試點選 `Validate` 的時候，伺服器不會立即收到請求，有些網址會直接通過，有些不會。感覺像是驗證網域名稱而不是請求。所以我先設定一個可以通過網址，儲存之後，再回來修改成我希望的網址)

# 驗證事件

**根據 Verify webhook events，後續事件會以底下格式回傳到後端網址**

```json
// HEADER
{
  "host": "example.com",
  "user-agent": "Zoom Marketplace/1.0a",
  "content-length": "110",
  "authorization": "Wk9PTV9BVVRIT1JJWkFUSU9O",
  "content-type": "application/json; charset=utf-8",
  "traceparent": "Wk9PTV9UUkFDRVBBUkVOVA",
  "x-forwarded-for": "{X_FORWARDED_FOR}",
  "x-forwarded-host": "example.com",
  "x-forwarded-proto": "https",
  "x-zm-request-timestamp": "1739923528",
  "x-zm-signature": "v0=WF9aT09NX1NJR05BVFVSRQ",
  "accept-encoding": "gzip"
}
```

```json
// BODY
{
    "event": "meeting.participant_joined",
    "payload": {
        "object": {
            "id": "82244097869",
            "type": 2,
            "uuid": "XH75gJvGT9a1ifLKFiQZZg==",
            "topic": "測試登入登出",
            "host_id": "2o2jq0llRrCukco3T2F-6Q",
            "duration": 30,
            "timezone": "Asia/Taipei",
            "start_time": "2026-09-17T01:31:03Z",
            "participant": {
                "id": "2o2jq0llRrCukco3T2F-6Q",
                "email": "ourscooltalc+two@gmail.com",
                "user_id": "16778240",
                "join_time": "2026-09-17T01:31:03Z",
                "public_ip": "125.229.112.83",
                "user_name": "ourscooltalc+two @gmail.com",
                "participant_uuid": "98179124-227F-5D41-8B78-2EDB2CFDCAC2",
                "participant_user_id": "2o2jq0llRrCukco3T2F-6Q"
            }
        },
        "account_id": "i6R1hq9zSZaLlZL3bHfSPg"
    },
    "event_ts": 1789608664357
}
```

我們需要把 BODY 進行雜湊之後跟 `x-zm-signature` 驗證是否一致。具體做法：

```php
$expectedSignature = 'v0=' . hash_hmac('sha256', $body, $token);

if (hash_equals($expectedSignature, 'x-zm-signature')) {
   ...
}
```

這邊補充一個資安資訊 `$expectedSignature`, `x-zm-signature` 兩個都是字串，當然可以用 == 來判斷是否相等。但會特別使用 hash_equals 進行檢查是為了避免時序攻擊（Time Attacking）

![Time Attacking](</2026-12-09_creating a zoom webhook/time-attacking.png>)

# 驗證是否進入會議室

目前已經接收 Zoom 事件，後續也儲存到資料庫，我們記錄了會議室的 ID 與登入者的 email 帳號，以及登入時間。

接著我們會建立系統排程，以每 5 分鐘為單位。由於課程多半是整點開始，但我們希望整點通知過後，再過五分鐘，如果還是沒進入教室，再通知一次。

- 首先撈出當時的課程，然後查找會議室 ID 與登入者的 email 帳號，如果三十分鐘內沒有登入紀錄。接著就發出 LINE 通知教師。
- 然後五分鐘之後，排程再次執行，一樣進行上述的檢查。

# 後記

整個流程在本機端搭配 ngrok 提供連外的 webhook url 其實很順利。我甚至沒有實作 zoom 的 CRC 驗證也能通過。（所以才說是 bug…）

```php
~/www/talc-api/src (main) » ./artisan serv

   INFO  Server running on [http://127.0.0.1:8000].

  Press Ctrl+C to stop the server
```

```php
~/www/talc-api/src (main) » ngrok http 8000

ngrok                                                                                                  (Ctrl+C to quit)

🚪 One gateway for every AI model. https://app.ngrok.ai

Session Status                online
Account                       adrian (Plan: Free)
Version                       3.39.11
Region                        Japan (jp)
Latency                       39ms
Web Interface                 http://127.0.0.1:4040
Forwarding                    https://2c94-125-229-112-83.ngrok-free.app -> http://localhost:8000

Connections                   ttl     opn     rt1     rt5     p50     p90
                              0       0       0.00    0.00    0.00    0.00
```

但是推送到測試環境，卻發現一樣的代碼，始終無法通過驗證。其中也排查了 Cloudflare、 web sever log 等等。最後有回頭實作 CRC 驗證。然後先用一個可以通過的網址之後，之後再改網址的方式進行設定。