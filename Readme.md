## Задание 1

### Скриншот docker ps

### Скриншот интерфейса Kibana (Discover с логами)

### Конфигурационные файлы
- [docker-compose.yml](elk-configs/docker-compose.yml)
- [logstash.conf](elk-configs/logstash.conf)
- [filebeat.yml](elk-configs/filebeat.yml)

## Задание 2

Индексный паттерн (Data View) `logstash-logs` создан для индексов `logstash-*`. 
Поле времени: `@timestamp`.

В Discover просматриваются логи от dummy-приложения `some_app`, которое генерирует рандомные сообщения с уровнями WARNING и ERROR.