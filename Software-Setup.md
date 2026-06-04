1. * Hardware: 
1. * HP Omen 16-wd0xxx
1. * 13th Gen Intel Core i5
1. * 64 GB DDR-5 RAM
1. * Windows 11
1. * VMWARE Workstation Pro
1. * 4TB Portable Drive

## Full Software Stack (Trading Platform + DevOps + Observability)

| Category | Software | Version / Notes |
|---------|----------|-----------------|
| **Operating System** | Rocky Linux 9.x | Kubernetes‑compatible |
| **Virtualization** | VMware Workstation Pro | Local lab environment |
| **Container Runtime** | containerd | Required for kubeadm |
| **Kubernetes** | v1.30.x | Installed via pkgs.k8s.io |
| **CNI Plugin** | Calico | Latest manifest |
| **Ingress** | NGINX Ingress Controller | Optional |
| **Monitoring (Open Source)** | Prometheus | Metrics collection |
| | Grafana | Dashboards |
| | Loki | Logs |
| | Alertmanager | Alerts |
| **Monitoring (Enterprise)** | Dynatrace | APM + full-stack monitoring |
| | Splunk | Enterprise logging + SIEM |
| **Databases** | PostgreSQL | Core trading DB |
| | TimescaleDB | Time-series storage |
| | Redis | Caching + queues |
| **Languages** | Python | Trading logic |
| | Java (Spring Boot) | Microservices |
| | JavaScript (Node.js + React) | Frontend + APIs |
| **Messaging / Queues** | Redis Queue (RQ) | Producer/consumer |
| **Trading Data APIs** | yfinance | Stocks |
| | Binance API | Crypto |
| | Polygon.io (optional) | Market data |
| **Open Source Trading Engines** | QuantConnect Lean | Backtesting engine |
| | Freqtrade | Crypto trading bot |
| | Backtrader | Python trading framework |
| | Zipline | Quant trading engine |
| **Authentication** | Django Auth | User system |
| | JWT | API tokens |
| **Frontend** | React | Dashboard |
| **Containers** | Docker | Local builds |
| | docker-compose | Local orchestration |
| **CI/CD** | GitHub Actions | Automation |
| **Cloud** | AWS | Deployment |
| **IaC** | Terraform | Infrastructure provisioning |
| **Payments** | Stripe | SaaS billing |
| **Marketing Automation** | Mautic | Email marketing |
| | Jasmin SMS | SMS gateway |
| | n8n | Workflow automation |
| **NLP / AI** | BeautifulSoup / Scrapy | Web scraping |
| | Sentiment analysis (NLP) | News + social sentiment |
| **Observability** | OpenTelemetry | Tracing |
| **Security** | IAM (AWS) | Access control |
| | TLS Certificates | Secure APIs |
