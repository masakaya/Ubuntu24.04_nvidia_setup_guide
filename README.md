# Ubuntu 24.04 + Docker + NVIDIA Container Toolkit セットアップ

Ubuntu 24.04でDockerコンテナからNVIDIA GPUを使用するための設定手順。

## 環境

- Ubuntu 24.04 LTS
- NVIDIA GeForce RTX 3050 (6GB)
- Docker 27.5.1 (docker.io パッケージ)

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
```bash
sudo nvidia-ctk runtime configure --runtime=docker
```

### 4. cgroup v2対応（重要）

Ubuntu 24.04はcgroup v2を使用しているため、以下の設定が必須：
```bash
sudo sed -i 's/#no-cgroups = false/no-cgroups = true/' /etc/nvidia-container-runtime/config.toml
```

確認：
```bash
cat /etc/nvidia-container-runtime/config.toml | grep no-cgroups
# no-cgroups = true と表示されればOK
```

### 5. Docker再起動
```bash
sudo systemctl restart docker
```

### 6. 動作確認
```bash
docker run --rm --gpus all nvidia/cuda:12.2.0-base-ubuntu22.04 nvidia-smi
```

GPU情報が表示されれば成功。

## トラブルシューティング

### エラー: `bpf_prog_query(BPF_CGROUP_DEVICE) failed: operation not permitted`

cgroup v2環境で発生。手順4の`no-cgroups = true`設定が必要。

### エラー: `could not select device driver "" with capabilities: [[gpu]]`

nvidia-container-toolkitが正しくインストールされていないか、Dockerが再起動されていない。

### `docker info | grep runtime`でnvidiaが表示されない

Ubuntu 24.04のdocker.ioパッケージでは`daemon.json`の`runtimes`設定が反映されない場合がある。ただし、`no-cgroups = true`を設定すれば`--gpus all`オプションは動作する。

## 参考

- [NVIDIA Container Toolkit Documentation](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)
