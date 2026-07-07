# Домашнее задание к занятию 14 «Средство визуализации Grafana»


## Задание 1. Запуск prometheus-grafana и подключение Datasource

1.Используя директорию help внутри этого домашнего задания, запустите связку prometheus-grafana.  
2.Зайдите в веб-интерфейс grafana, используя авторизационные данные, указанные в манифесте docker-compose.  
3.Подключите поднятый вами prometheus, как источник данных.  
4.Решение домашнего задания — скриншот веб-интерфейса grafana со списком подключенных Datasource.  

## Решение 1.

Для выполнения задания использовалась директория `help` из репозитория домашнего задания Netology:

```bash
git clone -b MNT-video https://github.com/netology-code/mnt-homeworks.git
cd mnt-homeworks/10-monitoring-03-grafana/help
```

Запуск контейнеров:

```bash
docker compose up -d
```

Веб-интерфейс Grafana доступен по адресу:

```text
http://localhost:3000
```

Данные для первого входа в Grafana доступны в  `docker-compose.yml`:


Prometheus подключён в Grafana как источник данных:

```text
Configuration → Data sources → Add data source → Prometheus
```

Параметры Datasource:

```text
Name: Prometheus
URL: http://prometheus:9090
Access: Server / Default
```

После настройки нажата кнопка:

```text
Save & Test
```

### Скриншот подключенного Datasource

![Список подключенных Datasource](img/task14_1_datasource.png)

---

## Задание 2. Dashboard и PromQL-запросы

Изучите самостоятельно ресурсы:

1.PromQL tutorial for beginners and humans.  
2.Understanding Machine CPU usage.  
3.Introduction to PromQL, the Prometheus query language.  

Создайте Dashboard и в ней создайте Panels:  

- утилизация CPU для nodeexporter (в процентах, 100-idle);  
- CPULA 1/5/15;  
- количество свободной оперативной памяти;  
- количество места на файловой системе.  
 
Для решения этого задания приведите promql-запросы для выдачи этих метрик, а также скриншот получившейся Dashboard.

## Решение 2.

Был создан Dashboard:

```text
Node Exporter Monitoring
```

В Dashboard добавлены Panels:

1. утилизация CPU для nodeexporter в процентах;
2. CPULA 1/5/15;
3. количество свободной оперативной памяти;
4. количество свободного места на файловой системе.

---

### 2.1. Утилизация CPU, 100 - idle

PromQL-запрос:

```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

`node_cpu_seconds_total{mode="idle"}` показывает время простоя CPU. Через `rate(...[5m])` считается скорость изменения за последние 5 минут. Затем из `100` вычитается процент idle, и получается реальная занятость CPU.

![CPU idle](img/task14_2_cpu.png)

---

### 2.2. CPULA 1/5/15

PromQL-запросы:

```promql
node_load1
```

```promql
node_load5
```

```promql
node_load15
```

Эти метрики показывают среднюю нагрузку на систему за 1, 5 и 15 минут. Для виртуальной машины с 2 CPU значение около `2` означает, что система уже загружена примерно на уровне количества доступных процессоров.

![CPU load](img/task14_2_cpu_load.png)

---

### 2.3. Количество свободной оперативной памяти

PromQL-запрос:

```promql
node_memory_MemAvailable_bytes
```

Используется именно `MemAvailable`, а не только `MemFree`, потому что Linux активно использует память под cache/buffers. `MemAvailable` лучше показывает, сколько памяти реально может быть выделено приложениям без активного swap.


![Memory](img/task14_2_memory.png)
---

### 2.4. Количество свободного места на файловой системе

PromQL-запрос:

```promql
node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay|squashfs"}
```
Запрос показывает доступное место на корневой файловой системе `/`. Файловые системы `tmpfs`, `overlay`, `squashfs` исключены, чтобы не учитывать временные и контейнерные mount points.

![Memory](img/task14_2_filesystem.png)

---

### Скриншот Dashboard

![Dashboard с метриками Node Exporter](img/task14_2_dashboard.png)

---

## Задание 3. Alert-правила

1.Создайте для каждой Dashboard подходящее правило alert — можно обратиться к первой лекции в блоке «Мониторинг».  
2.В качестве решения задания приведите скриншот вашей итоговой Dashboard.  

## Решение 3.

Для каждой панели Dashboard были добавлены alert-правила.

### 3.1. Alert для CPU

Условие:

```text
CPU usage > 80% в течение 5 минут
```

PromQL-запрос:

```promql
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

Назначение alert:

Если процессор долго загружен выше 80%, это может означать проблему с производительностью, зависший процесс или нехватку CPU-ресурсов.

---

### 3.2. Alert для CPULA

Условие:

```text
node_load1 > 2 в течение 5 минут
```

PromQL-запрос:

```promql
node_load1
```

Назначение alert:

Так как виртуальная машина имеет 2 CPU, значение load average выше `2` в течение нескольких минут говорит о том, что задач больше, чем процессоры успевают обрабатывать без очереди.

---

### 3.3. Alert для свободной оперативной памяти

Условие:

```text
MemAvailable < 512 MiB в течение 5 минут
```

PromQL-запрос:

```promql
node_memory_MemAvailable_bytes
```

Назначение alert:

Если доступной оперативной памяти осталось меньше 512 MiB, система может начать активно использовать swap или завершать процессы при нехватке памяти.

---

### 3.4. Alert для свободного места на диске

Условие:

```text
Filesystem available < 2 GiB в течение 5 минут
```

PromQL-запрос:

```promql
node_filesystem_avail_bytes{mountpoint="/",fstype!~"tmpfs|overlay|squashfs"}
```

Назначение alert:

Если на корневом разделе осталось меньше 2 GiB, могут начаться проблемы с логами, Docker volume, обновлениями пакетов и работой приложений.

---

### Скриншот настройки alert-правила

![Dashboard с alert-правилами](img/task14_2_alert.png)

### Скриншот итоговой Dashboard с alert-правилами

![Dashboard с alert-правилами](img/task14_2_alert_dash.png)

---

## Задание 4. JSON MODEL Dashboard

1.Сохраните ваш Dashboard.Для этого перейдите в настройки Dashboard, выберите в боковом меню «JSON MODEL». Далее скопируйте отображаемое json-содержимое в отдельный файл и сохраните его.  
2.В качестве решения задания приведите листинг этого файла.  

## Решение 4.

Dashboard был сохранён через:

```text
Dashboard settings → JSON Model
```

Листинг JSON-модели:

```json
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": "-- Grafana --",
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "gnetId": null,
  "graphTooltip": 0,
  "id": 1,
  "links": [],
  "panels": [
    {
      "alert": {
        "alertRuleTags": {},
        "conditions": [
          {
            "evaluator": {
              "params": [
                2
              ],
              "type": "gt"
            },
            "operator": {
              "type": "and"
            },
            "query": {
              "params": [
                "A",
                "5m",
                "now"
              ]
            },
            "reducer": {
              "params": [],
              "type": "avg"
            },
            "type": "query"
          }
        ],
        "executionErrorState": "alerting",
        "for": "5m",
        "frequency": "1m",
        "handler": 1,
        "name": "CPU Load Average 1/5/15 alert",
        "noDataState": "no_data",
        "notifications": []
      },
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 0
      },
      "hiddenSeries": false,
      "id": 4,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.0",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "node_load1",
          "interval": "",
          "legendFormat": "",
          "refId": "A"
        },
        {
          "expr": "node_load5",
          "hide": false,
          "interval": "",
          "legendFormat": "",
          "refId": "B"
        },
        {
          "expr": "node_load15",
          "hide": false,
          "interval": "",
          "legendFormat": "",
          "refId": "C"
        }
      ],
      "thresholds": [
        {
          "colorMode": "critical",
          "fill": true,
          "line": true,
          "op": "gt",
          "value": 2,
          "visible": true
        }
      ],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "CPU Load Average 1/5/15",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "alert": {
        "alertRuleTags": {},
        "conditions": [
          {
            "evaluator": {
              "params": [
                524288000
              ],
              "type": "lt"
            },
            "operator": {
              "type": "and"
            },
            "query": {
              "params": [
                "A",
                "5m",
                "now"
              ]
            },
            "reducer": {
              "params": [],
              "type": "avg"
            },
            "type": "query"
          }
        ],
        "executionErrorState": "alerting",
        "for": "5m",
        "frequency": "1m",
        "handler": 1,
        "name": "Memory Available alert",
        "noDataState": "no_data",
        "notifications": []
      },
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 12,
        "y": 0
      },
      "hiddenSeries": false,
      "id": 6,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.0",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "node_memory_MemAvailable_bytes",
          "interval": "",
          "legendFormat": "",
          "refId": "A"
        }
      ],
      "thresholds": [
        {
          "colorMode": "critical",
          "fill": true,
          "line": true,
          "op": "lt",
          "value": 524288000,
          "visible": true
        }
      ],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "Memory Available",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "alert": {
        "alertRuleTags": {},
        "conditions": [
          {
            "evaluator": {
              "params": [
                80
              ],
              "type": "gt"
            },
            "operator": {
              "type": "and"
            },
            "query": {
              "params": [
                "A",
                "5m",
                "now"
              ]
            },
            "reducer": {
              "params": [],
              "type": "avg"
            },
            "type": "query"
          }
        ],
        "executionErrorState": "alerting",
        "for": "5m",
        "frequency": "1m",
        "handler": 1,
        "name": "High CPU usage",
        "noDataState": "no_data",
        "notifications": []
      },
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 0,
        "y": 8
      },
      "hiddenSeries": false,
      "id": 2,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.0",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "100 - (avg by(instance) (rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)",
          "hide": false,
          "interval": "",
          "legendFormat": "",
          "refId": "A"
        }
      ],
      "thresholds": [
        {
          "colorMode": "critical",
          "fill": true,
          "line": true,
          "op": "gt",
          "value": 80,
          "visible": true
        }
      ],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "CPU utilization, %",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    },
    {
      "alert": {
        "alertRuleTags": {},
        "conditions": [
          {
            "evaluator": {
              "params": [
                2147483648
              ],
              "type": "lt"
            },
            "operator": {
              "type": "and"
            },
            "query": {
              "params": [
                "A",
                "5m",
                "now"
              ]
            },
            "reducer": {
              "params": [],
              "type": "avg"
            },
            "type": "query"
          }
        ],
        "executionErrorState": "alerting",
        "for": "5m",
        "frequency": "1m",
        "handler": 1,
        "name": "FileSystem free space alert",
        "noDataState": "no_data",
        "notifications": []
      },
      "aliasColors": {},
      "bars": false,
      "dashLength": 10,
      "dashes": false,
      "datasource": null,
      "fieldConfig": {
        "defaults": {
          "custom": {}
        },
        "overrides": []
      },
      "fill": 1,
      "fillGradient": 0,
      "gridPos": {
        "h": 8,
        "w": 12,
        "x": 12,
        "y": 8
      },
      "hiddenSeries": false,
      "id": 8,
      "legend": {
        "avg": false,
        "current": false,
        "max": false,
        "min": false,
        "show": true,
        "total": false,
        "values": false
      },
      "lines": true,
      "linewidth": 1,
      "nullPointMode": "null",
      "options": {
        "alertThreshold": true
      },
      "percentage": false,
      "pluginVersion": "7.4.0",
      "pointradius": 2,
      "points": false,
      "renderer": "flot",
      "seriesOverrides": [],
      "spaceLength": 10,
      "stack": false,
      "steppedLine": false,
      "targets": [
        {
          "expr": "node_filesystem_avail_bytes{mountpoint=\"/\",fstype!~\"tmpfs|overlay|squashfs\"}",
          "interval": "",
          "legendFormat": "",
          "refId": "A"
        }
      ],
      "thresholds": [
        {
          "colorMode": "critical",
          "fill": true,
          "line": true,
          "op": "lt",
          "value": 2147483648,
          "visible": true
        }
      ],
      "timeFrom": null,
      "timeRegions": [],
      "timeShift": null,
      "title": "FileSystem free space",
      "tooltip": {
        "shared": true,
        "sort": 0,
        "value_type": "individual"
      },
      "type": "graph",
      "xaxis": {
        "buckets": null,
        "mode": "time",
        "name": null,
        "show": true,
        "values": []
      },
      "yaxes": [
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        },
        {
          "format": "short",
          "label": null,
          "logBase": 1,
          "max": null,
          "min": null,
          "show": true
        }
      ],
      "yaxis": {
        "align": false,
        "alignLevel": null
      }
    }
  ],
  "refresh": false,
  "schemaVersion": 27,
  "style": "dark",
  "tags": [],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-6h",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "",
  "title": "Node Exporter Monitoring",
  "uid": "VZjbhkLDz",
  "version": 8
}

```

---
