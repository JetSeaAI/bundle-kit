# MOOS 任務發佈指南

## 前置作業

### 1. 準備主機

安裝 Docker Engine、Docker Compose、Docker Buildx 與 OpenSSL（產生金鑰的工具）。
若目前的 Linux 使用者尚未加入 `docker` 群組，請以管理員權限加入：

```bash
sudo usermod -aG docker "$USER"
```

登出再登入後，確認不加 `sudo` 即可執行 `docker ps`。`docker` 群組成員具備相當於主機 root 的權限，
只應將受信任的使用者加入此群組。以下指令請在 `bundle-kit/` 目錄執行。

下載 Docker 客戶端映像：
```bash
# 正在處理客戶端註冊或安裝時，下載 client image
./pull-images.sh client
# 指定版本（預設 latest）：
./pull-images.sh client -t v0.0.1
```

下載 Docker 發行者映像（私有映像，需要先 `docker login`）：
```bash
# 正在建立範本或交付檔時，下載 publish image
./pull-images.sh publish
# 指定版本（預設 latest）：
./pull-images.sh publish -t v0.0.1
```

### 2. 準備金鑰

在執行 Compose 前，依本機角色準備金鑰。請以一般主機使用者執行，不要使用 `sudo`：

- 客戶端：

  ```bash
  bash ./generate_client_keys.sh
  ```

- 發行者：

  ```bash
  bash ./generate_publisher_keys.sh
  ```

腳本會建立 `~/.mmp-cred/`，並產生對應角色的私鑰與公鑰：

| 角色 | 私鑰 | 公鑰 |
|---|---|---|
| 客戶端 | `mmp_client` | `mmp_client.pub` |
| 發行者 | `mmp_publisher` | `mmp_publisher.pub` |

### 3. 編輯設定

編輯 `docker-compose.publisher.yaml` 的 `x-settings`，填入發行者主機與交付資料：

| 設定 | 填入內容 |
|---|---|
| `MRAN_DIR` | MOOS-ROS-Autonomous-Navigation (MRAN) 專案的絕對路徑 |
| `LICENSE_FILE` | 此客戶已簽發的 `.lic` 檔案絕對路徑 |
| `MISSION_FOLDER` | 已準備完成的 MOOS 任務資料夾絕對路徑 |
| `TARGET` | MOOS-ROS-Autonomous-Navigation (MRAN) 中具有 `manifest-TARGET.yaml` 的客戶識別值 |

## 操作流程

直接使用 `docker compose`，無需設定 Docker socket 或 TPM 的群組 ID。
`enrollment`、`create`、`install` 在容器內以 root 執行，新增的檔案在主機上可能由 root 擁有。

### 1. 客戶端：製作 enrollment 檔案，並提供給發行者

執行：

```bash
docker compose -f docker-compose.client.yaml run --rm enrollment
```

將 `enrollment/bundle-enrollment.tar` 傳給發行者。客戶保留本機 `~/.mmp-cred/`，
不要傳送其中的私鑰。

### 2. 發行者：放入客戶註冊檔

將收到的 `bundle-enrollment.tar` 放到發行者的 `enrollment/` 目錄。

### 3. 發行者：準備 MOOS 任務

將已準備完成的任務放在 `MISSION_FOLDER` 指定的位置。在任務資料夾中需包含 [`deployment.yaml`](deployment-template.yaml)。可將[`deployment-template.yaml`](deployment-template.yaml) 複製至任務資料夾中，命名為 `deployment.yaml` 並依需求修改。

### 4. 發行者：建立客戶交付範本

執行：

```bash
docker compose -f docker-compose.publisher.yaml run --rm template
```

編輯產生的 `delivery/template/`：填妥 `README.md`、圖資、設定及應用程式 `.env`，
移除所有 TODO。確認各應用程式使用相同的 `MISSION_PACKAGE`，並填入任務中存在的
`MISSION_COMPONENT`。

### 5. 發行者：建立交付檔案

確認範本、`LICENSE_FILE` 與 `MISSION_FOLDER` 設定正確後執行：

```bash
docker compose -f docker-compose.publisher.yaml run --rm create
```

將產生的 `delivery/bundle-delivery.tar` 傳給客戶。不要傳送原始任務資料夾或發行者私鑰。

### 6. 客戶端：安裝交付檔

將收到的檔案存為 `delivery/bundle-delivery.tar`，再執行：

```bash
docker compose -f docker-compose.client.yaml run --rm install
```

安裝完成後，依 `install/runtime/README.md` 的指示啟動 MOOS 任務。
