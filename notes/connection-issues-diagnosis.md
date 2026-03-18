# Діагностика проблем підключення: Віддалений артефакт ↔ WhisperLiveKit

## Типові проблеми та рішення

### 1. Mixed Content (HTTPS → WS)

**Проблема:** Браузер блокує незахищене WebSocket (`ws://`) з HTTPS-сторінки.

**Симптом:** `Mixed Content: The page was loaded over HTTPS but attempted to connect to the insecure WebSocket endpoint 'ws://...'`

**Рішення:**
- Або відкривати HTML артефакт по `http://` (не https)
- Або налаштувати WhisperLiveKit з SSL:
  ```bash
  wlk --ssl-certfile cert.pem --ssl-keyfile key.pem --host 0.0.0.0
  ```
  Тоді використовувати `wss://your-server:8000/asr`
- Self-signed cert: `openssl req -x509 -newkey rsa:2048 -keyout key.pem -out cert.pem -days 365 -nodes`

### 2. CORS для WebSocket

**Проблема:** WebSocket НЕ підлягає CORS (це не HTTP-запит), але деякі проксі/фреймворки можуть блокувати Origin.

**Рішення:** WhisperLiveKit (FastAPI) за замовчуванням приймає будь-який Origin для WebSocket. Якщо використовується nginx reverse proxy — додати:
```nginx
location /asr {
    proxy_pass http://127.0.0.1:8000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

### 3. Firewall / Binding

**Проблема:** Сервер слухає на `127.0.0.1` (localhost) — зовнішні клієнти не можуть підключитися.

**Рішення:**
```bash
wlk --host 0.0.0.0 --port 8000
```

Перевірити: `curl http://YOUR_IP:8000/` — повинна відкритися веб-сторінка.

### 4. Claude API CORS

**Проблема:** Anthropic API не відповідає на запити з браузера.

**Рішення:** Обов'язковий заголовок:
```
anthropic-dangerous-direct-browser-access: true
```
Без нього CORS-запит буде заблоковано.

### 5. Мікрофон у небезпечному контексті

**Проблема:** `getUserMedia()` працює тільки в secure context (HTTPS або localhost).

**Рішення:** Відкривати файл через `localhost` або HTTPS. Для Chrome є прапор:
```
chrome://flags/#unsafely-treat-insecure-origin-as-secure
```
Додати туди адресу вашого сервера.

### 6. Timeout / Disconnect WebSocket

**Проблема:** WebSocket закривається через неактивність (nginx default 60s).

**Рішення (nginx):**
```nginx
proxy_read_timeout 3600s;
proxy_send_timeout 3600s;
```

## Чек-лист для запуску

1. [ ] WhisperLiveKit запущений з `--host 0.0.0.0`
2. [ ] Порт 8000 відкритий у firewall
3. [ ] Якщо HTTPS — використовувати `wss://` + SSL сертифікат
4. [ ] Якщо HTTP — відкривати артефакт теж по HTTP або з localhost
5. [ ] API ключ Anthropic введений
6. [ ] Заголовок `anthropic-dangerous-direct-browser-access: true` присутній
7. [ ] Браузер дозволяє мікрофон (secure context)
