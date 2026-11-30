# 土竜 mogura

macOS LaunchAgent を使った SSH トンネル常駐ツール 🕳️

## 特徴

- `~/.ssh/config` の Host 設定を活用
- ポートフォワード (`-L`) とダイナミックトンネル (`-D`) に対応
- LaunchAgent の KeepAlive で自動再接続
- 複数トンネルの同時管理
- シェルスクリプトで依存なし

## インストール

```bash
git clone https://github.com/yourusername/mogura.git
cd mogura
./install.sh
```

`~/.local/bin` が PATH に含まれていない場合は、シェル設定に追加:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

## 使い方

### 1. SSH config にトンネル設定を追加

```plain text
# ~/.ssh/config
Host my-dev-tunnel
    HostName example.com
    User myuser
    IdentityFile ~/.ssh/id_ed25519
    LocalForward 3306 localhost:3306
    LocalForward 6379 localhost:6379
    DynamicForward 1080
```

### 2. mogura に登録

```bash
mogura add dev --host my-dev-tunnel
```

これで自動的に LaunchAgent が作成され、トンネルが開始されます。

### 3. 確認

```bash
# 状態確認
mogura status

# 一覧表示
mogura list

# ログ確認
mogura logs dev
```

## コマンド

| コマンド | 説明 |
|---------|------|
| `mogura add <name> --host <ssh-host>` | トンネル追加・起動 |
| `mogura remove <name>` | トンネル削除 |
| `mogura start <name>` | 開始 |
| `mogura stop <name>` | 停止 |
| `mogura restart <name>` | 再起動 |
| `mogura status [name]` | 状態確認 |
| `mogura list` | 一覧 |
| `mogura enable <name>` | 自動起動を有効化して開始 |
| `mogura disable <name>` | 自動起動を無効化して停止 |
| `mogura logs <name>` | ログ表示 |
| `mogura upgrade [name]` | plistを最新設定で再生成 |

## ディレクトリ構成

```plain text
~/.config/mogura/
├── tunnels/              # トンネル設定
│   └── {name}.conf

~/Library/LaunchAgents/
└── com.mogura.tunnel.{name}.plist

~/.local/log/mogura/      # ログ
├── {name}.log
└── {name}.err
```

## 仕組み

1. `mogura add` でトンネル設定ファイルと LaunchAgent plist を生成
2. LaunchAgent がログイン時に自動起動
3. SSH 接続が切れると KeepAlive により自動再接続
4. ネットワーク切断時は待機、復帰時に再接続

### LaunchAgent 設定

- `RunAtLoad: true` - ログイン時自動起動
- `KeepAlive: true` - プロセス終了時に自動再起動
- `ThrottleInterval: 10` - 再起動間隔 10秒

### 自動起動の有効・無効

`KeepAlive: true` の LaunchAgent は `RunAtLoad: false` にしても読み込まれた時点で起動するため、自動起動の制御には launchd の disabled 設定（`launchctl enable` / `launchctl disable`）を使用しています。

- `mogura disable <name>` は launchd 上でジョブを無効化し、実行中であれば停止します。この設定は再ログイン後も維持されます
- `mogura enable <name>` は launchd 上でジョブを有効化し、トンネルを開始します
- `mogura start <name>` は自動起動の設定を変更せずにトンネルを開始します。無効化されたトンネルを一時的に使いたい場合に利用できます

### SSH 接続オプション

- `ServerAliveInterval=15` - 15秒ごとにサーバーに生存確認
- `ServerAliveCountMax=3` - 3回失敗で切断（約45秒で検知）
- `TCPKeepAlive=yes` - TCP層でもキープアライブ
- `ControlMaster=yes` / `ControlPersist=no` - トンネルの SSH プロセスを多重化のマスターとしてフォアグラウンドで動かす

### ControlMaster との併用

`~/.ssh/config` で `ControlMaster` / `ControlPersist` を設定している場合でも、mogura の SSH プロセスはバックグラウンドに切り離されず、LaunchAgent の管理下で動作します。`ControlPath` は `~/.ssh/config` の設定をそのまま使うため、同じホストへの `ssh` や `scp` は mogura の接続を使い回せます。

- `mogura stop` するとマスター接続が切れるため、その接続を使い回している SSH セッションも切断されます
- mogura の起動前に同じホストのマスター接続が存在する場合、mogura は多重化せずに単独で接続します

## アンインストール

```bash
./uninstall.sh
```

## ライセンス

MIT
