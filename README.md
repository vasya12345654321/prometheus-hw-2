# Prometheus. Часть 2

**Misha Lukyanov**

---

## Задание 1

Создал alert rule:

```yaml
- alert: NodeDown
  expr: up{job="node_exporter"} == 0
  for: 1m
```

Остановил node_exporter.

Результат — статус Pending:

<img width="3840" height="1365" alt="задание 1" src="https://github.com/user-attachments/assets/0f77e72c-a59c-4ad7-a748-0a21ecc526bb" />


---

## Задание 2

Установил Alertmanager и подключил к Prometheus.

Результат — статус Firing:

<img width="3840" height="1402" alt="задание 2" src="https://github.com/user-attachments/assets/a6048ef7-66e3-48a6-8d29-997995efca54" />


Alertmanager:

<img width="3840" height="1552" alt="задание 2-2" src="https://github.com/user-attachments/assets/51b6a32f-c802-4460-b1a4-8456fe84b345" />


---

## Задание 3

Запустил cAdvisor и подключил к Prometheus.

Метрики:

<img width="3840" height="2035" alt="задание 3" src="https://github.com/user-attachments/assets/9233fb09-0bc2-4c42-a722-3adec62d8492" />


Targets:
<img width="3840" height="1665" alt="задание 3-1" src="https://github.com/user-attachments/assets/74cb4e41-f83d-4506-abdc-5528d5e5a103" />


---

## Задание 4

Создал дашборд Grafana:

* CPU
* RAM
* Docker

<img width="3705" height="1517" alt="задание 4" src="https://github.com/user-attachments/assets/6f49df1c-e272-4385-bc8d-aad01b15f486" />

