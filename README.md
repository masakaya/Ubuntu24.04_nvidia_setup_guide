# Ubuntu 24.04 + Docker + NVIDIA Container Toolkit セットアップ

Ubuntu 24.04でDockerコンテナからNVIDIA GPUを使用するための設定手順。

## 環境

- Ubuntu 24.04 LTS
- NVIDIA GeForce RTX 5070 Ti / RTX 3050 等
- Docker 28.x (docker.io パッケージ)
- NVIDIA Driver 590.x

## 手順

### 1. NVIDIAドライバのインストール
```bash
sudo apt update
sudo apt install -y nvidia-driver-550
sudo reboot
```

確認：
```bash
nvidia-smi
```

### 2. NVIDIA Container Toolkitのインストール
```bash
# リポジトリ追加
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg

curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list

# インストール
sudo apt update
sudo apt install -y nvidia-container-toolkit nvidia-docker2
```

### 3. Docker設定

#### System Docker（root）の場合
```bash
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

#### Rootless Docker（推奨）の場合
```bash
mkdir -p ~/.config/docker
cat > ~/.config/docker/daemon.json << 'EOF'
{
    "default-runtime": "nvidia",
    "runtimes": {
        "nvidia": {
            "args": [],
            "path": "/bin/nvidia-container-runtime"
        }
    }
}
EOF
systemctl --user restart docker
```

### 4. cgroup v2対応（重要）

Ubuntu 24.04はcgroup v2を使用しているため、以下の設定が必須：
```bash
sudo sed -i 's/#no-cgroups = false/no-cgroups = true/' /etc/nvidia-container-runtime/config.toml
```

確認：
```bash
grep no-cgroups /etc/nvidia-container-runtime/config.toml
# no-cgroups = true と表示されればOK
```

### 5. 動作確認
```bash
docker run --rm --runtime=nvidia nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi
```

GPU情報が表示されれば成功。

## デフォルトでGPUを有効にする

毎回 `--runtime=nvidia` や `--gpus all` を指定するのが面倒な場合：

### System Docker
```bash
sudo tee /etc/docker/daemon.json << 'EOF'
{
    "default-runtime": "nvidia",
    "runtimes": {
        "nvidia": {
            "args": [],
            "path": "/bin/nvidia-container-runtime"
        }
    }
}
EOF
sudo systemctl restart docker
```

### Rootless Docker
```bash
cat > ~/.config/docker/daemon.json << 'EOF'
{
    "default-runtime": "nvidia",
    "runtimes": {
        "nvidia": {
            "args": [],
            "path": "/bin/nvidia-container-runtime"
        }
    }
}
EOF
systemctl --user restart docker
```

これで指定なしでGPUが使える：
```bash
docker run --rm nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi
```

## System Docker vs Rootless Docker

| 項目 | System Docker | Rootless Docker |
|------|---------------|-----------------|
| ソケット | `/var/run/docker.sock` | `/run/user/<UID>/docker.sock` |
| 権限 | root | ユーザー権限 |
| ファイル所有者 | root | ユーザー |
| GPU対応 | 標準サポート | 設定が必要 |
| 推奨用途 | サーバー | 開発（MLモデル等） |

### 切り替え方法
```bash
# System Docker を使う
export DOCKER_HOST=unix:///var/run/docker.sock

# Rootless Docker を使う
export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock
```

`.bashrc` に追加して永続化：
```bash
echo 'export DOCKER_HOST=unix:///run/user/$(id -u)/docker.sock' >> ~/.bashrc
```

## docker-compose でのGPU使用

### デフォルトruntimeがnvidiaの場合
特別な設定不要。

### 明示的に指定する場合
```yaml
services:
  app:
    image: nvidia/cuda:12.0.0-base-ubuntu22.04
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

または：
```yaml
services:
  app:
    image: nvidia/cuda:12.0.0-base-ubuntu22.04
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
```

## トラブルシューティング

### エラー: `bpf_prog_query(BPF_CGROUP_DEVICE) failed: operation not permitted`

cgroup v2環境で発生。`no-cgroups = true`設定が必要。

### エラー: `could not select device driver "" with capabilities: [[gpu]]`

1. nvidia-container-toolkitが正しくインストールされていない
2. Dockerが再起動されていない
3. **Rootless Dockerを使っているが設定していない**

Rootlessの場合は `~/.config/docker/daemon.json` を確認。

### エラー: `Failed to initialize NVML: Unknown Error`

`--gpus all` ではなく `--runtime=nvidia` を使う：
```bash
docker run --rm --runtime=nvidia -e NVIDIA_VISIBLE_DEVICES=all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi
```

### `docker info | grep runtime` でnvidiaが表示されない

System DockerとRootless Dockerの両方が動いている可能性。使用中のソケットを確認：
```bash
echo $DOCKER_HOST
docker info | grep "Default Runtime"
```

## CDIモード（参考）

CDI (Container Device Interface) は新しいデバイス管理規格。Docker 25+で対応。

```bash
# CDIスペック生成
sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml

# CDIモードで実行
docker run --rm --device nvidia.com/gpu=all nvidia/cuda:12.0.0-base-ubuntu22.04 nvidia-smi
```

現状は `--runtime=nvidia` の方が安定している。

## 参考

- [NVIDIA Container Toolkit Documentation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
- [Docker Rootless Mode](https://docs.docker.com/engine/security/rootless/)
