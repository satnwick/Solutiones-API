# Solutiones API — Документация для мерчантов

**Версия API:** v1  
**Base URL:** `https://api.solutiones.club`    
**Платёжная страница:** `https://pay.solutiones.club`

---

## Аутентификация

Все запросы к API должны содержать API-ключ в заголовке:

```
X-Api-Key: sk_your_api_key_here
```

или

```
Authorization: Bearer sk_your_api_key_here
```

API-ключ можно создать в личном кабинете: **Настройки → API ключи**.

> Храните ключ в безопасности. Не передавайте его в URL, не публикуйте в клиентском коде. При компрометации — деактивируйте ключ в личном кабинете и создайте новый.

---

## Эндпоинты

### 1. Создать платёж

```
POST /api/v1/payments
```

Создаёт платёж и возвращает ссылку на страницу оплаты. Перенаправьте вашего клиента по `paymentUrl`.

**Тело запроса (JSON):**

| Поле           | Тип    | Обязательно | Описание                                       |
|----------------|--------|-------------|-------------------------------------------------|
| `amount`       | number | ✅          | Сумма в RUB                                     |
| `orderId`      | string | ✅          | Ваш внутренний ID заказа (уникальный)           |
| `description`  | string | ❌          | Описание платежа (видно клиенту на странице)     |
| `method`       | string | ❌          | Метод оплаты. По умолчанию: `sbp`               |
| `customerEmail`| string | ❌          | Email клиента                                   |
| `customerPhone`| string | ❌          | Телефон клиента (формат: `79001234567`)          |
| `successUrl`   | string | ❌          | URL редиректа после успешной оплаты             |
| `failUrl`      | string | ❌          | URL редиректа при неудаче                       |

> Если `successUrl` или `failUrl` не указаны — используются значения из настроек мерчанта в личном кабинете.

**Пример запроса:**

```bash
curl -X POST https://api.solutiones.club/api/v1/payments \
  -H "Content-Type: application/json" \
  -H "X-Api-Key: sk_your_api_key_here" \
  -d '{
    "amount": 1500,
    "orderId": "order-123",
    "description": "Оплата подписки",
    "method": "sbp",
    "customerEmail": "client@example.com",
    "successUrl": "https://yoursite.com/success",
    "failUrl": "https://yoursite.com/fail"
  }'
```

**Ответ (201 Created):**

```json
{
  "id": "cm5abc123def456",
  "status": "pending",
  "amount": 1500,
  "currency": "RUB",
  "method": "sbp",
  "orderId": "order-123",
  "paymentUrl": "https://pay.solutiones.club/cm5abc123def456",
  "createdAt": "2025-03-24T13:00:00.000Z"
}
```

**Что делать дальше:**
1. Перенаправьте клиента на `paymentUrl`
2. Клиент оплачивает на платёжной странице (нажимает кнопку «Оплатить через СБП»)
3. После оплаты клиент автоматически перенаправляется на ваш `successUrl`
4. Опрашивайте `GET /api/v1/payments/{id}` каждые 5–10 сек до финального статуса

---

### 2. Получить статус платежа

```
GET /api/v1/payments/{id}
```

Возвращает текущий статус и данные платежа.

**Пример запроса:**

```bash
curl https://api.solutiones.club/api/v1/payments/cm5abc123def456 \
  -H "X-Api-Key: sk_your_api_key_here"
```

**Ответ (200 OK):**

```json
{
  "id": "cm5abc123def456",
  "amount": 1500,
  "currency": "RUB",
  "method": "sbp",
  "status": "success",
  "orderId": "order-123",
  "customerEmail": "client@example.com",
  "description": "Оплата подписки",
  "createdAt": "2025-03-24T13:00:00.000Z",
  "updatedAt": "2025-03-24T13:02:30.000Z"
}
```

---

### 3. Список платежей

```
GET /api/v1/payments
```

Возвращает список платежей с пагинацией и фильтрами.

**Query-параметры:**

| Параметр    | Тип    | Описание                                    |
|-------------|--------|---------------------------------------------|
| `limit`     | number | Количество записей (макс. 100, по умолч. 20)|
| `offset`    | number | Смещение для пагинации (по умолч. 0)        |
| `status`    | string | Фильтр по статусу: `pending`, `success`, `failed` |
| `order_id`  | string | Фильтр по вашему orderId                    |

**Пример запроса:**

```bash
curl "https://api.solutiones.club/api/v1/payments?status=success&limit=10" \
  -H "X-Api-Key: sk_your_api_key_here"
```

**Ответ (200 OK):**

```json
{
  "payments": [
    {
      "id": "cm5abc123def456",
      "amount": 1500,
      "currency": "RUB",
      "method": "sbp",
      "status": "success",
      "orderId": "order-123",
      "customerEmail": "client@example.com",
      "createdAt": "2025-03-24T13:00:00.000Z",
      "updatedAt": "2025-03-24T13:02:30.000Z"
    }
  ],
  "total": 1,
  "limit": 10,
  "offset": 0
}
```

---

## Проверка статуса платежа

Подтверждение оплаты происходит **автоматически** на стороне Solutiones. Для получения текущего статуса используйте `GET /api/v1/payments/{id}`.

**Рекомендуемый подход:** опрашивайте эндпоинт с интервалом **5–10 секунд** до получения финального статуса (`success` или `failed`). Платёжная страница `pay.solutiones.club/{id}` также автоматически обновляет статус для клиента.

---

## Статусы платежей

| Статус    | Описание                              | Финальный |
|-----------|---------------------------------------|-----------|
| `pending` | Ожидает оплаты                        | Нет       |
| `success` | Оплачен                               | Да        |
| `failed`  | Отклонён / истёк / не оплачен         | Да        |

> Платёж со статусом `pending` автоматически переходит в `failed` через **30 минут**, если не был оплачен.

---

## Методы оплаты

| Код    | Название                    |
|--------|-----------------------------|
| `sbp`  | Система быстрых платежей    |

> Доступные методы оплаты и лимиты настраиваются администратором. Уточняйте актуальные лимиты у поддержки.

---

## Коды ошибок

| HTTP код | Описание                                                   |
|----------|------------------------------------------------------------|
| `400`    | Некорректный запрос (неверные параметры, превышены лимиты)  |
| `401`    | Невалидный, неактивный или отсутствующий API ключ          |
| `404`    | Платёж не найден (или принадлежит другому мерчанту)        |
| `500`    | Внутренняя ошибка сервера                                  |

**Формат ошибки:**

```json
{
  "error": "Описание ошибки"
}
```

**Типичные ошибки при создании платежа:**

| Ошибка                                     | Причина                                            |
|--------------------------------------------|----------------------------------------------------|
| `Сумма (amount) обязательна и должна быть > 0` | Не передан `amount` или значение ≤ 0           |
| `orderId обязателен`                       | Не передан `orderId`                               |
| `Метод оплаты "xxx" недоступен`            | Метод не существует или отключён глобально         |
| `Метод "xxx" не подключён у мерчанта`      | Метод не активирован для вашего аккаунта           |
| `Минимальная сумма: X RUB`                 | Сумма ниже минимального лимита метода              |
| `Максимальная сумма: X RUB`                | Сумма выше максимального лимита метода             |

---

## Процесс интеграции

1. **Получите аккаунт** — администратор создаст для вас аккаунт мерчанта
2. **Войдите** в личный кабинет: `dash.solutiones.club`
3. **Создайте API-ключ** — Настройки → API ключи → Создать
4. **Настройте URLs** — укажите Success URL, Fail URL в настройках
5. **Интегрируйте API** — создавайте платежи через `POST /api/v1/payments`
6. **Перенаправляйте клиента** на `paymentUrl` из ответа
7. **Отслеживайте статус** — опрашивайте `GET /api/v1/payments/{id}` каждые 5–10 сек

### Схема работы

```
Ваш сервер                  Solutiones                    Клиент
    |                            |                            |
    |-- POST /api/v1/payments -->|                            |
    |<-- { paymentUrl } --------|                            |
    |                            |                            |
    |-- redirect --------------->|-----> pay.solutiones.club  |
    |                            |       (страница оплаты)    |
    |                            |                            |
    |                            |<----- клиент оплачивает ---|
    |                            |                            |
    |                            |-----> redirect successUrl  |
    |                            |                            |
    |-- GET /api/v1/payments/id->|                            |
    |<-- { status: "success" } --|                            |
    |                            |                            |
    |   (выдаёте товар/услугу)   |                            |
```

---

## Примеры интеграции

### Node.js

```javascript
const API_KEY = "sk_your_api_key_here";
const API_BASE = "https://api.solutiones.club";

// Создать платёж
async function createPayment(amount, orderId, description) {
  const res = await fetch(`${API_BASE}/api/v1/payments`, {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "X-Api-Key": API_KEY,
    },
    body: JSON.stringify({ amount, orderId, description }),
  });
  return res.json();
}

// Проверить статус
async function getPayment(paymentId) {
  const res = await fetch(`${API_BASE}/api/v1/payments/${paymentId}`, {
    headers: { "X-Api-Key": API_KEY },
  });
  return res.json();
}

// Использование
const payment = await createPayment(1500, "order-123", "Оплата подписки");
console.log("Ссылка на оплату:", payment.paymentUrl);
// Перенаправьте клиента на payment.paymentUrl

// Позже — проверить статус
const result = await getPayment(payment.id);
if (result.status === "success") {
  console.log("Оплата подтверждена!");
}
```

### Python

```python
import requests

API_KEY = "sk_your_api_key_here"
API_BASE = "https://api.solutiones.club"
HEADERS = {"X-Api-Key": API_KEY, "Content-Type": "application/json"}

# Создать платёж
def create_payment(amount, order_id, description=""):
    resp = requests.post(
        f"{API_BASE}/api/v1/payments",
        json={"amount": amount, "orderId": order_id, "description": description},
        headers=HEADERS,
    )
    return resp.json()

# Проверить статус
def get_payment(payment_id):
    resp = requests.get(
        f"{API_BASE}/api/v1/payments/{payment_id}",
        headers=HEADERS,
    )
    return resp.json()

# Использование
payment = create_payment(1500, "order-123", "Оплата подписки")
print("Ссылка:", payment["paymentUrl"])

result = get_payment(payment["id"])
if result["status"] == "success":
    print("Оплата подтверждена!")
```

### PHP

```php
<?php
$apiKey = "sk_your_api_key_here";
$apiBase = "https://api.solutiones.club";

// Создать платёж
function createPayment($amount, $orderId, $description = "") {
    global $apiKey, $apiBase;
    $ch = curl_init("$apiBase/api/v1/payments");
    curl_setopt($ch, CURLOPT_POST, true);
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_HTTPHEADER, [
        "Content-Type: application/json",
        "X-Api-Key: $apiKey",
    ]);
    curl_setopt($ch, CURLOPT_POSTFIELDS, json_encode([
        "amount" => $amount,
        "orderId" => $orderId,
        "description" => $description,
    ]));
    $response = curl_exec($ch);
    curl_close($ch);
    return json_decode($response, true);
}

// Проверить статус
function getPayment($paymentId) {
    global $apiKey, $apiBase;
    $ch = curl_init("$apiBase/api/v1/payments/$paymentId");
    curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);
    curl_setopt($ch, CURLOPT_HTTPHEADER, ["X-Api-Key: $apiKey"]);
    $response = curl_exec($ch);
    curl_close($ch);
    return json_decode($response, true);
}

$payment = createPayment(1500, "order-123", "Оплата подписки");
echo "Ссылка: " . $payment["paymentUrl"] . "\n";
// Перенаправьте клиента: header("Location: " . $payment["paymentUrl"]);

// Позже — проверить статус
$result = getPayment($payment["id"]);
if ($result["status"] === "success") {
    echo "Оплата подтверждена!\n";
}
```

---

## FAQ

**Как тестировать интеграцию?**  
Создайте платёж через API и откройте `paymentUrl` — вы увидите платёжную страницу. Для тестирования оплаты используйте реальный СБП-перевод на минимальную сумму.

**Через сколько подтверждается платёж?**  
Обычно в течение 5–15 секунд после оплаты клиентом.

**Что если клиент не оплатил?**  
Платёж автоматически переходит в статус `failed` через 30 минут.

**Как узнать о проблемах с оплатой?**  
Следите за статусами через API. В личном кабинете также отображается вся история транзакций.

**Можно ли отменить платёж?**  
Платёж со статусом `pending` автоматически отменяется по истечении времени. Ручная отмена не поддерживается через API.

---

## Поддержка

По вопросам интеграции: **business@solutiones.at**
