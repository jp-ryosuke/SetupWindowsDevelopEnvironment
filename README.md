## 概要
- PC の初期設定時に必要なパッケージ類のインストールについてまとめる個人的な備忘録
- 構成として以下をインストールし開発に最低限必要な環境を作る
  - Windows
    - Git
    - Chrome
    - Microsoft VisualStudioCode
    - WSL2 (Ubuntu 24.0.4)
  - WSL2 (Ubuntu 24.0.4)
    - Docker
    - containerd

## Windows での設定
- PowerShell にて以下のコマンドを実行して管理者権限で PowerShell を起動する
- 実行ポリシーを Unrestricted に変更する
```powershell
start-process powershell -verb runas
set-executionpolicy Unrestricted -Scope CurrentUser
get-executionpolicy -L
exit
```

- 再度 PowerShell を起動して以下のコマンドを実行して必要なツールをインストールする
```powershell
winget source update
winget install --id Git.Git -e --source winget
winget install --id Google.Chrome -e --source winget
winget install --id Microsoft.VisualStudioCode -e --source winget
```

- コントロールパネル > プログラムと機能 > Windows の機能の有効化または無効化 を開く
- 以下の2つを有効化する
  - Linux 用 Windows サブシステム
  - Windows ハイパーバイザープラットフォーム
- 以下のコマンドを実行して WSL で Ubuntu 24.04 をインストールする
```powershell
wsl --set-default-version 2
wsl --list --online
wsl --install -d Ubuntu-24.04
wsl --set-default Ubuntu-24.04
```

## WSL での設定
- 起動するとまずユーザ名とパスワードの設定を求められるので任意で設定する
- 以下のコマンドを実行して必要なライブラリやツールをインストールする
- ここではついでに AWSCLI もインストールしている
```sh
sudo apt-get update && sudo apt-get upgrade -y
sudo apt-get install -y wget unzip curl ca-certificates gnupg lsb-release

# Reference install AWSCLI
# https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html#getting-started-install-instructions
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

- 以下のコマンドを実行して Docker とその他プラグイン類をインストールする
```sh
# Reference install docker
# https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF

sudo apt-get update && sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

- 以下のコマンドを実行して hello-world コンテナが実行できることを確認する
```sh
sudo systemctl enable --now docker.service
sudo systemctl enable --now containerd.service
sudo systemctl status docker.service
sudo systemctl status containerd.service
sudo docker run hello-world
```

- 以下のコマンドを実行して非 root ユーザでも docker コマンドを実行できるようにする
```sh
# Reference Linux post-installation steps for Docker Engine
# https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user

sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker
docker run hello-world
```
