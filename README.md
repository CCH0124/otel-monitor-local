# OpenTelemetry 本地監控環境

## 📖 專案簡介

這是一個基於 **OpenTelemetry** 的完整可觀測性（Observability）本地開發環境，整合了現代化的監控堆棧，提供**指標（Metrics）**、**日誌（Logs）**、**追蹤（Traces）** 三大支柱的統一收集、儲存與視覺化方案。

### 核心特色

- 🔄 **統一遙測收集**：使用 OpenTelemetry Collector 作為中央數據處理樞紐
- 📊 **指標監控**：Prometheus 儲存時序數據，支援 Remote Write
- 📝 **日誌聚合**：Loki 3.0 原生支援 OTLP 協定，自動結構化日誌索引
- 🔍 **分散式追蹤**：Tempo 提供高效能追蹤儲存與查詢
- 📈 **統一視覺化**：Grafana 整合三種資料源，支援 Exemplar 與 TraceID 關聯跳轉
- 🐳 **容器化部署**：完全使用 Docker Compose，一鍵啟動完整環境

---

## 系統架構

```
┌─────────────┐
│   應用程式   │ (FastAPI / 其他服務)
│  OTLP SDK   │
└──────┬──────┘
       │ gRPC/HTTP (4317/4318)
       ▼
┌─────────────────────────────┐
│  OpenTelemetry Collector    │
│  - 接收 OTLP 資料            │
│  - 批次處理與轉換            │
│  - 路由到不同後端            │
└──┬─────────┬─────────┬──────┘
   │         │         │
   ▼         ▼         ▼
┌──────┐  ┌──────┐  ┌──────┐
│Prome-│  │ Loki │  │Tempo │
│theus │  │ 日誌 │  │ 追蹤  │
└──┬───┘  └──┬───┘  └──┬───┘
   │         │         │
   └─────────┴─────────┘
            │
            ▼
      ┌──────────┐
      │ Grafana  │
      │ 視覺化   │
      └──────────┘
```

---

## 快速開始

### 系統需求

- **Docker** >= 20.10
- **Docker Compose** >= 2.0
- 可用端口：`3001`, `3100`, `3200`, `4317`, `4318`, `5514`, `9091`

### 啟動步驟

#### 1. 建立 Docker 網路

```bash
docker network create o11y
```

#### 2. 啟動核心服務（Collector、Prometheus、Grafana）

```bash
docker compose -p o11y -f docker-compose.yml up -d
```

#### 3. （可選）啟動日誌服務

```bash
docker compose -p o11y -f docker-compose-log.yml up -d
```

#### 4. （可選）啟動追蹤服務

```bash
docker compose -p o11y -f docker-compose-trace.yml up -d
```

#### 5. 啟動完整堆棧（一次啟動所有服務）

```bash
docker compose -p o11y \
  -f docker-compose.yml \
  -f docker-compose-log.yml \
  -f docker-compose-trace.yml \
  up -d
```

### 停止並清除資料

```bash
docker compose -p o11y -f docker-compose.yml down --volumes
docker compose -p o11y -f docker-compose-log.yml down --volumes
docker compose -p o11y -f docker-compose-trace.yml down --volumes
```

---

## 服務說明

### OpenTelemetry Collector

- **容器名稱**：`otel-collector`
- **埠口**：
  - `4317` - OTLP gRPC
  - `4318` - OTLP HTTP
  - `5514` - Syslog (TCP/UDP)
- **功能**：
  - 接收來自應用程式的 OTLP 遙測數據
  - 批次處理與記憶體限制保護
  - 將 Metrics 寫入 Prometheus Remote Write
  - 將 Logs 透過 OTLP 轉送至 Loki
  - 將 Traces 轉送至 Tempo

### Prometheus

- **容器名稱**：`o11y-prometheus`
- **埠口**：`9091` (Web UI)
- **功能**：
  - 時序資料庫，儲存 Metrics
  - 支援 Remote Write 接收 OTel Collector 資料
  - 抓取 Tempo 與應用程式的原生 Prometheus Exporter
  - 支援 Exemplar（範例追蹤）功能

### Grafana

- **容器名稱**：`o11y-grafana`
- **埠口**：`3001` (Web UI)
- **預設帳密**：`admin` / `admin`
- **功能**：
  - 統一視覺化平台
  - 預先配置三種資料源（Prometheus、Loki、Tempo）
  - 支援 Exemplar 點擊跳轉至 Tempo Trace
  - 支援從 Loki Log 中的 TraceID 跳轉至 Tempo
  - 支援從 Tempo Span 跳轉回 Loki 查看相關日誌

### Loki

- **容器名稱**：`loki`
- **埠口**：`3100` (HTTP API / OTLP)
- **功能**：
  - 日誌聚合系統，類似 Prometheus 的日誌版本
  - 原生支援 OTLP 協定（Loki 3.0+）
  - 自動索引 `service.name`、`service.namespace`、`service.version`、`service.environment`
  - 支援結構化元數據（Structured Metadata）

### Tempo

- **容器名稱**：`o11y-tempo`
- **埠口**：`3200` (HTTP API)
- **功能**：
  - 分散式追蹤後端
  - 接收 OTLP Traces
  - 自動生成 Service Graph 與 Span Metrics
  - 將 Metrics 推送回 Prometheus（Service Graph、延遲分佈等）

---

## 🔄 資料流向

### Metrics Pipeline

```
應用程式 OTLP SDK
    ↓
OTel Collector (4317/4318)
    ↓ [prometheusremotewrite exporter]
Prometheus Remote Write API
    ↓
Grafana 查詢顯示
```

### Logs Pipeline

```
應用程式 OTLP SDK
    ↓
OTel Collector (4317/4318)
    ↓ [otlphttp/logs exporter]
Loki OTLP Endpoint (3100)
    ↓
Grafana Loki 資料源
    ↓ (TraceID 自動連結)
Tempo Trace 詳情
```

### Traces Pipeline

```
應用程式 OTLP SDK
    ↓
OTel Collector (4317/4318)
    ↓ [otlp/tempo exporter]
Tempo gRPC API (4317)
    ↓
Tempo Metrics Generator
    ↓ (span metrics, service graph)
Prometheus Remote Write
    ↓
Grafana 統一查詢
```

---

## ⚙️ 設定說明

### OpenTelemetry Collector 設定

**檔案位置**：`otel-collector-config.local.yaml`

**關鍵設定**：

- **Receivers**：接收 OTLP (gRPC/HTTP) 與 Prometheus 格式
- **Processors**：`batch`（批次處理）、`memory_limiter`（記憶體保護）
- **Exporters**：
  - `prometheusremotewrite` - 寫入 Prometheus
  - `otlphttp/logs` - 寫入 Loki
  - `otlp/tempo` - 寫入 Tempo
- **Pipelines**：分離處理 metrics、traces、logs

### Loki OTLP 設定

**檔案位置**：`loki/loki-config.yaml`

**重要特性**：

```yaml
limits_config:
  allow_structured_metadata: true
  otlp_config:
    resource_attributes:
      attributes_config:
        - action: index_label
          attributes:
            - service.name
            - service.namespace
            - service.version
            - service.environment
```

這個設定會自動將 OpenTelemetry Resource Attributes 提升為 Loki Label，可在 Grafana 中直接用於過濾查詢。

### Tempo Metrics Generator

**檔案位置**：`tempo/tempo-config.yaml`

**功能**：

- `service-graphs` - 自動生成服務依賴關係圖
- `span-metrics` - 將 Span 資料轉換為 RED Metrics (Rate, Error, Duration)
- 支援將 Exemplar（範例追蹤）寫回 Prometheus

### Grafana 資料源關聯

**檔案位置**：`grafana/provisioning/datasources/datasource.yaml`

**三種跳轉支援**：

1. **Prometheus → Tempo**：點擊 Exemplar 直接查看對應的 Trace
2. **Loki → Tempo**：日誌中的 `trace_id` 欄位自動連結
3. **Tempo → Loki**：從 Span 跳轉回查看時間範圍內的相關日誌

---

## 使用方式

### 存取 Grafana

1. 開啟瀏覽器：http://localhost:3001
2. 登入帳號：`admin` / `admin`
3. 前往 **Explore** 或 **Dashboards**

### 查詢範例

#### Prometheus 查詢（Metrics）

```promql
# 查看 OTel Collector 收到的 Span 數量
otelcol_receiver_accepted_spans{job="otel-collector-aggregated"}

# 查看 FastAPI 請求延遲
histogram_quantile(0.95, sum(rate(http_server_duration_bucket[5m])) by (le))
```

#### Loki 查詢（Logs）

```logql
# 查詢特定服務的日誌
{service_name="fastapi-app"}

# 查詢包含錯誤的日誌
{service_name="fastapi-app"} |= "ERROR"

# 透過 TraceID 查詢
{service_name="fastapi-app"} | json | trace_id="abc123def456"
```

#### Tempo 查詢（Traces）

- 在 Grafana Explore 選擇 **Tempo** 資料源
- 使用 **TraceID** 搜尋：直接貼上完整的 TraceID
- 使用 **Search**：依據 `service.name`、`duration`、`status` 等條件查詢

---

## 常見問題

### 1. 啟動時提示端口被占用

**解決方式**：修改 `docker-compose.yml` 中的端口映射

```yaml
ports:
  - "13001:3000"  # 將 Grafana 改為其他端口
```

### 2. Grafana 看不到資料

**檢查步驟**：

```bash
# 確認所有容器正常運行
docker ps | grep o11y

# 查看 OTel Collector 日誌
docker logs otel-collector

# 確認資料源連線狀態
# Grafana → Configuration → Data Sources → Test
```

### 3. Loki 無法接收 OTLP 日誌

**確認版本**：Loki 必須使用 3.0+ 版本才支援 OTLP 原生接口

```bash
docker exec loki loki --version
```

### 4. Tempo 沒有生成 Service Graph

**檢查設定**：確認 `tempo-config.yaml` 中啟用了 `metrics_generator`

```yaml
overrides:
  defaults:
    metrics_generator:
      processors: [service-graphs, span-metrics, local-blocks]
```

---

## 參考資料

- [OpenTelemetry 官方文件](https://opentelemetry.io/docs/)
- [Prometheus 文件](https://prometheus.io/docs/)
- [Grafana Loki 文件](https://grafana.com/docs/loki/)
- [Grafana Tempo 文件](https://grafana.com/docs/tempo/)
- [Grafana 官方文件](https://grafana.com/docs/grafana/)

---

## 專案結構

```bash
.
├── docker-compose.yml              # 主要服務 (Collector, Prometheus, Grafana)
├── docker-compose-log.yml          # Loki 日誌服務
├── docker-compose-trace.yml        # Tempo 追蹤服務
├── otel-collector-config.local.yaml # OTel Collector 設定
├── grafana/
│   ├── dashboards/                 # 儀表板 JSON 定義
│   │   └── fastapi-observability.json
│   └── provisioning/
│       ├── dashboards/             # 儀表板自動載入設定
│       │   └── main.yaml
│       └── datasources/            # 資料源自動設定
│           └── datasource.yaml
├── loki/
│   └── loki-config.yaml            # Loki 設定（含 OTLP 支援）
├── prometheus/
│   ├── prometheus.yml              # Prometheus 抓取設定
│   ├── config/                     # Service Discovery 設定
│   └── rules/                      # 告警規則
└── tempo/
    └── tempo-config.yaml           # Tempo 設定（含 Metrics Generator）
```

---
