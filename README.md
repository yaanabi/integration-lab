## Лабораторная работа по интеграции информационных систем с использованием n8n и PostgreSQL.

## Реализация

Реализованы два workflow:

1. **CMS Spare Parts Synchronization** - получение деталей из CMS с пагинацией и сохранение в PostgreSQL. Новые записи добавляются, существующие обновляются, удалённые из CMS сохраняются в БД.
2. **Historical Spare Parts Export** - формирование CSV из PostgreSQL и отправка в Report API.

## Запуск

1. Создать `.env` по примеру `.env.example`.
2. Запустить контейнеры:

   ```bash
   docker compose up -d
   ```

3. Выполнить SQL-скрипт из папки `sql` для создания таблицы.
4. Открыть n8n: http://localhost:5678
5. Импортировать workflow из папки `workflows`.
6. Настроить подключения к PostgreSQL и API.
