# AGENTS.md

Спільна локальна інфраструктура сервісів Laba: один Traefik, мережа `laba_network`, реєстр
сервісів `services.yaml` і команди Makefile, що клонують і піднімають сервіси. Як це працює
для людей — у `README.md`.

Відповідай і пиши документацію українською; код, коментарі в коді й Makefile — англійською.

Карта Laba, спільні правила й архітектура — у `Laba/docs/` (`rules.md`, `architecture.md`); тут — лише цей
репозиторій.

## Цей репозиторій

- **`services.yaml` — єдине місце, де описано сервіс.** Новий сервіс — один блок там, з `db_port`
  наступним у серії (55001, 55002, ...; 55000 — template-symfony-service). Поля пояснено на початку файлу.
  Фронтенд — теж блок, з `dir: Frontends` і без `db_port`: його `make up` / `stop` / `down` викликаються так само.
  Екземпляр регіону (`game-sol`) — блок з `instance_of: <сервіс>`, `region`, `cpus` і своїм `db_port`: без свого
  репозиторію, його `make up` / `stop` / `down` — це `make region-up` / `region-stop` / `region-down` того сервісу
  (Laba/Services/game/docs/regions.md).
- **Формат реєстру плаский навмисно:** його читає `bin/registry.py` регулярними виразами, без PyYAML.
  Не вводь вкладеності, якорів, багаторядкових значень чи списків, яких там ще немає; новий формат —
  лише разом зі зміною `registry.py`. Скрипти `bin/` — Python 3 лише зі стандартною бібліотекою.
- **Згенероване не правиться вручну:** `generated/` і `dynamic/fallback-*.yml` створює `make gen`
  з реєстру. Спільні middleware — у `dynamic/middleware.yml`, його можна правити.
- **Секрети:** ключ на кожну пару «хто → кого». У `services.yaml` — лише `keys:` того, хто викликає
  (змінна → сервіс); справжні значення — лише в `services.local.yaml` (gitignored), `api_keys:` у того,
  кого викликають. У `.env.local` обох сторін ключі пише `make secrets` (у того, кого викликають, —
  `API_CLIENT_<ХТО>_KEY` для `laba_service.api_access`), а не рука.
- **Спільні сервіси** (Redis `laba_redis`, брокер `laba_rabbitmq`, пошта `laba_mailpit`) — у `docker-compose.yml`;
  як ними користуються сервіси й хости `.localhost` / `.local` — `Laba/docs/architecture.md`.

## Перевірка

Після зміни `services.yaml` або `bin/`:

```bash
make check   # дублікати db_port / хостів, невідомі учасники груп
make gen     # генерація без помилок
```

Зміну Makefile або `traefik.yml` перевір на живому Traefik: `make traefik-up`, далі
`curl -s http://127.0.0.1:8080/api/http/routers` і `logs/access.log`.

## Не робити

- Не змінювати репозиторії сервісів і бандлів без згоди користувача: `make` тут лише викликає їхні
  власні команди.
- Не запускати `make down` / `make stop` / `make checkout` без прохання: вони зачіпають сервіси,
  з якими користувач може працювати.
