# 🖥️ Local Monitoring Stack

Учебный стек для практики мониторинга, логирования и работы с очередями.

## Сервисы

| Сервис | URL | Логин / Пароль |
|---|---|---|
| Grafana | http://localhost:3000 | admin / admin |
| Prometheus | http://localhost:9090 | — |
| RabbitMQ | http://localhost:15672 | guest / guest |
| Zabbix Web | http://localhost:8080 | Admin / zabbix |
| Elasticsearch | http://localhost:9200 | — |
| Kibana | http://localhost:5601 | — |

## Запуск

```bash
docker-compose up -d
```

## Остановка

```bash
docker-compose down
```

## Архитектура

```
RabbitMQ ──► Prometheus (rabbitmq_prometheus plugin) ──► Grafana
                    ▲
              prometheus.yml

Elasticsearch ◄──── Postman / Logstash / Filebeat
      │
      ▼
   Kibana

Zabbix-DB (MySQL)
      │
Zabbix-Server
      │
 Zabbix-Web
```

## Что настроено

### Grafana + Prometheus
- Datasource Prometheus подключён (`http://prometheus:9090`)
- Метрики RabbitMQ собираются через встроенный экспортер на порту `15692`
- Дашборд с метрикой `rabbitmq_queue_messages`
- Алерт на длину очереди > 5 сообщений с уведомлением в Telegram

### RabbitMQ
- Включён плагин `rabbitmq_prometheus` для экспорта метрик
- Management UI доступен на порту `15672`
- AMQP порт `5672` для подключения приложений

### ELK
- Elasticsearch в режиме single-node без авторизации
- Kibana подключена к Elasticsearch
- Индекс `logs` для тестовых логов
- KQL для поиска: `level: "ERROR"`, `service: "payment-service"`

### Zabbix
- MySQL база данных
- Zabbix Server подключён к БД
- Web-интерфейс на порту `8080`

## Отправка тестовых логов в Elasticsearch

```bash
curl -X POST "http://localhost:9200/logs/_doc" \
  -H "Content-Type: application/json" \
  -d '{
    "timestamp": "2026-03-20T10:00:00",
    "level": "ERROR",
    "service": "payment-service",
    "message": "Payment failed for user 12345",
    "user_id": "12345"
  }'
```

## Включение Prometheus-экспортера RabbitMQ

```bash
docker exec -it grafana-test-rabbitmq-1 rabbitmq-plugins enable rabbitmq_prometheus
docker-compose restart rabbitmq
```

## Полезные команды

```bash
# Статус контейнеров
docker ps

# Логи конкретного сервиса
docker-compose logs -f rabbitmq

# Перезапуск одного сервиса
docker-compose restart grafana

# Остановить и удалить контейнеры
docker-compose down
```
