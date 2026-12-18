# ЛР №6 — Безпечний клієнт-серверний застосунок з SSL/TLS

Навчальний проєкт на Python (`server.py`, `client.py`, `analyze_logs.py`) з локальним CA, TLS 1.2/1.3, bcrypt-автентифікацією, сесійними токенами, прикладним HMAC-SHA256 і JSONL-логуванням.

## Зміни відносно шаблону
- `server.py`: спільний ключ `APP_HMAC_SECRET` читається зі змінної середовища замість випадкової генерації при кожному запуску.
- `users.json`: перегенеровано bcrypt-хеш для тестового користувача `alice`.

## Запуск
```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
bash scripts/gencerts.sh
export APP_HMAC_SECRET="$(python -c 'import secrets; print(secrets.token_hex(32))')"
python server.py --host 127.0.0.1 --port 8443 --cert certs/server.crt --key certs/server.key --ca certs/ca.crt
python client.py --host 127.0.0.1 --port 8443 --ca certs/ca.crt --user alice --password <PASS> --msg "hello TLS lab6" --shared_hmac "$APP_HMAC_SECRET"
python analyze_logs.py logs/server.jsonl
```
