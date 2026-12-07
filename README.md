# komodo-lab

免洗的 Komodo + Grafana 學習環境。跑在 pve39 的 **VM 730 `komodo-lab`**（10.77.0.30，只有內網，2 vCPU / 4 GiB / 30G）。用完直接在 pve39 執行 `qm stop 730 && qm destroy 730`，整台刪掉。

## 一、整體流程

```
你改 monitoring/ 底下的檔案 → git push 到 GitHub
        ↓（最多 1 分鐘）
Komodo Procedure「auto-deploy-monitoring」每分鐘執行 DeployStackIfChanged
        ↓ 發現 GitHub 上有新 commit
Komodo Core 叫 Periphery：git pull → docker compose up -d
        ↓
Grafana / Prometheus / node-exporter 換成新的設定
```

| 元件 | 角色 | 跑在哪 |
|---|---|---|
| GitHub `djhih/komodo-lab` | **唯一的設定來源**（compose 檔、Prometheus 設定、Grafana dashboard） | GitHub |
| Komodo Core | 網頁介面 + API + 排程，資料存在 MongoDB | VM 730 的 `komodo` compose（手動起的，見 `~/komodo/`） |
| Komodo Periphery | 每台主機上的 agent，真正去執行 `git` 和 `docker compose` | 同上 |
| Stack `monitoring` | 「從哪個 repo 的哪個目錄部署哪份 compose」 | Komodo 裡的設定 |
| Grafana | dashboard 和 datasource 用 provisioning 檔從 Git 載入 | 由 Komodo 部署 |

> 只改 `monitoring/` 以外的檔案（例如這份 README）不會觸發部署：12-08 實測改 dashboard 有部署、只改 README 沒有。
>
> 為什麼不用 webhook：VM 在內網，GitHub 打不進來，所以改用排程每分鐘檢查。對外的正式環境通常用 GitHub webhook → Komodo，push 後幾秒就部署。

## 二、連進去

在筆電的 `~/.ssh/config` 加上：

```text
Host komodo-lab
    HostName 10.77.0.30
    User jjd
    ProxyJump pve39
    IdentityFile ~/.ssh/id_ed25519_lab
    IdentitiesOnly yes
    LocalForward 9120 localhost:9120
    LocalForward 3000 localhost:3000
    LocalForward 9090 localhost:9090
```

然後開一個終端機執行 `ssh komodo-lab`，保持連線，瀏覽器就能開：

| 網址 | 是什麼 | 帳號 | 密碼 |
|---|---|---|---|
| <http://localhost:9120> | Komodo | `admin` | `ssh komodo-lab cat komodo/admin-password.txt` |
| <http://localhost:3000> | Grafana | `admin` | `ssh komodo-lab cat komodo/grafana-password.txt` |
| <http://localhost:9090> | Prometheus | 不用登入 | |

## 三、在 Komodo 裡逛一圈

1. **Servers → Local**：這台 VM。看得到 CPU／記憶體，**Containers** 頁列出主機上「所有」容器（包括不是 Komodo 開的 `komodo-*`）。
2. **Stacks → monitoring**：
   - **Config**：來源是 GitHub repo、`run_directory = monitoring`、Environment 只有 `[[GRAFANA_ADMIN_PASSWORD]]`。
   - **Info**：Komodo 從 Git 讀到的 compose 內容、目前部署的 commit（deployed hash）和 GitHub 上最新的 commit（latest hash）。
   - **Services / Log / Terminal**：每個容器的狀態、log、進容器的 shell。
3. **Settings → Variables**：`GRAFANA_ADMIN_PASSWORD` 是 secret，Git 裡只有 `[[...]]` 佔位字，部署時才替換。**密碼不進 Git** 就是靠這個。
4. **Procedures → auto-deploy-monitoring**：每分鐘一次，Git 有變更才部署。
5. **Updates**（右上角或各資源的 Updates 分頁）：每次部署是誰、何時、跑了哪些指令、輸出什麼。這就是之前說的「判斷是不是 Komodo 開的」要看的地方。

## 四、練習：用 Git 改 Grafana

1. 改 `monitoring/grafana/dashboards/node.json`（例如改標題、加一個 panel），commit 後 push。
2. 等 1 分鐘，看 Komodo 的 **Updates** 出現一筆 `DeployStackIfChanged` → `DeployStack`。
3. 重新整理 Grafana 的「Komodo Lab / Node（VM 730）」，就會看到變化。
4. 在 Grafana UI 上直接改這個 dashboard 會被擋（`allowUiUpdates: false`）：**Git 才是唯一的來源**。

其他可以玩的：

- 改 `compose.yaml` 換 Grafana 版本，看 Komodo 怎麼重建容器。
- 在 Komodo 按 **Stop / Start / Restart** 對照 **Deploy**：前三個不會改 `Created` 時間，只有 Deploy 會重建容器。
- 把 `komodo/resources.toml` 接到 Komodo 的 **Syncs**（Resource Sync），讓 Stack 和 Procedure 本身也由 Git 管。

## 五、檔案

```
monitoring/                    ← Stack 的 run_directory
├── compose.yaml               ← Grafana + Prometheus + node-exporter
├── prometheus.yml
└── grafana/
    ├── provisioning/          ← datasource、dashboard 來源
    └── dashboards/node.json
komodo/resources.toml          ← Komodo 裡這個 lab 的設定（匯出參考）
```

VM 上（`ssh komodo-lab`）：

- `~/komodo/`：Komodo 本身的 compose（`mongo.compose.yaml`、`compose.env`）、密碼檔、`kapi.sh`（呼叫 Komodo API 的小工具）。
- `/etc/komodo/stacks/monitoring/`：Periphery 從 GitHub clone 下來、實際拿去部署的目錄。
