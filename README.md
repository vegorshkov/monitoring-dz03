# monitoring-dz03
Домашнее задание к занятию 15 «Система сбора логов Elastic Stack»

Создадим структуру и поднимем контейнеры:
![alt text](image.png)

![alt text](image-1.png)
![alt text](image-2.png)

Проверяем логи и фиксируем через 5 минут статус контейнеров:
![alt text](image-3.png)

Траблшутинг:
![alt text](image-4.png)

Проверяем что filebeat отправляет логи
![alt text](image-5.png)

Проверили что Logstash получает от Filebeat события и индексирует в Elasticsearch.
![alt text](image-6.png)

Проверка документов с хоста в Elastic Search
![alt text](image-7.png)

Проверка доступности kibana
![alt text](image-8.png)

![alt text](image-9.png)

Пять контейнеров, зафиксировано через 5 минут
![alt text](image-10.png)

Настройка Кибана, чтобы увидет логи
![alt text](image-11.png)
![alt text](image-12.png)
![alt text](image-13.png)
![alt text](image-14.png)

Логи увиделись в очереди
![alt text](image-15.png)

Состояние red индекс не сбрасывается, пробую перезапустить
![alt text](image-16.png)

Провел сравнение настроек кластеров и сорректировал порты и режим работы нод
Скорректировал
![alt text](image-17.png)

![alt text](image-18.png)

![alt text](image-19.png)

![alt text](image-20.png)
Discover        Data View   Create
![alt text](image-21.png)

![alt text](image-22.png)
Поиск
![alt text](image-23.png)

Смотрим какие индексы приходят:
![alt text](image-24.png)

Место закончилось, чистим логи:
![alt text](image-25.png)

Настраиваем:
![alt text](image-26.png)

Делаем запрос видим пайплайн живой.
![alt text](image-27.png)

Stack Management --> Data Views --> Create data view
![alt text](image-28.png)

Создан DataView в Кибане
![alt text](image-29.png)

![alt text](image-30.png)

Data View

![alt text](image-31.png)

![alt text](image-32.png)

![alt text](image-33.png)

![alt text](image-34.png)

![alt text](image-35.png)
![alt text](image-36.png)

Видим логи за последний час
![alt text](image-37.png)

Добавили фильтеринг
![alt text](image-38.png)

![alt text](image-39.png)

Визуализация:
![alt text](image-40.png)

![alt text](image-41.png)
![alt text](image-42.png)
![alt text](image-43.png)
![alt text](image-44.png)
![alt text](image-45.png)

