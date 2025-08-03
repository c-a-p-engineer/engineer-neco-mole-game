# 🦀 Tauri DevContainer Template

このリポジトリは、[Tauri](https://tauri.app/) アプリを **VSCode DevContainer** 上で開発・クロスビルド（Linux/Windows）するためのテンプレートです。

---

## ✅ 特徴

* Rust + Node.js 環境を自動構築
* Linux用 Tauri 依存ライブラリプリインストール済み
* **x86\_64-pc-windows-gnu 向けの `.exe` クロスビルドが可能**
* GUIアプリの X11 プレビューに対応（VcXsrv や XQuartz）
* VSCode拡張（Rust, Tauri, ESLint, Prettier）導入済み

---

## 📦 必要環境

* [Docker Desktop](https://www.docker.com/products/docker-desktop)
* [Visual Studio Code](https://code.visualstudio.com/)
* VSCode 拡張機能:
  `Dev Containers`（公式）

> 💡 Windowsユーザーは [VcXsrv](https://sourceforge.net/projects/vcxsrv/) が必要です。

---

## 🚀 クイックスタート

1. このリポジトリをクローン：

   ```bash
   git clone https://github.com/your-name/tauri-devcontainer.git
   cd tauri-devcontainer
   ```

2. VSCode で「Reopen in Container」

3. Tauri アプリを作成：

   ```bash
   npm create tauri-app
   cd tauri-app
   npm install
   ```

4. 実行（GUI表示）：

   ```bash
   npm run tauri dev
   ```

---

## 🖥️ GUI表示設定（X11）

### Windows (VcXsrv)

1. VcXsrv を起動（Display 0）
2. DevContainer 内で以下を確認：

   ```bash
   echo $DISPLAY  # → host.docker.internal:0 など
   ```

### Linux

```bash
xhost +local:
```

`devcontainer.json` に以下を追加：

```json
"runArgs": [
  "--env", "DISPLAY=${env:DISPLAY}",
  "--volume", "/tmp/.X11-unix:/tmp/.X11-unix"
]
```

### macOS (XQuartz)

1. XQuartz 起動
2. 環境変数を設定：

   ```bash
   export DISPLAY=host.docker.internal:0
   ```

---

## 📂 プロジェクト構成

```
.
├── .devcontainer/
│   ├── devcontainer.json
│   └── Dockerfile
├── tauri-app/             # ← `npm create tauri-app` により作成
└── README.md
```

---

## 🧪 テストとビルド

### フロントエンドだけ試す

```bash
cd tauri-app
npm run dev
```

外部ブラウザからアクセスしたい場合：

```bash
npm run dev -- --host 0.0.0.0
```

---

### Linux 向けビルド（.deb, .AppImage）

デフォルトでは、`npm run tauri build` を実行すると、環境に応じて `.deb` または `.AppImage` のいずれかが生成されます。

両方の形式を同時にビルドしたい場合は、`tauri.conf.json` の `bundle.targets` を設定するか、環境変数で指定します。

#### 1. tauri.conf.json で指定する方法

`tauri-app/src-tauri/tauri.conf.json` を開き、`bundle` セクションに `targets` を追加します。

```json
"bundle": {
  "targets": ["deb", "appimage"],
  "identifier": "com.tauri.dev",
  "icon": [
    "icons/32x32.png",
    "icons/128x128.png",
    "icons/128x128@2x.png",
    "icons/icon.icns",
    "icons/icon.ico"
  ]
}
```

その後、通常のビルドコマンドを実行します。

```bash
npm run tauri build
```

#### 2. 環境変数で指定する方法

ビルドコマンドの実行時に、`TAURI_BUNDLE_TARGETS` 環境変数を設定します。

```bash
TAURI_BUNDLE_TARGETS=deb,appimage npm run tauri build
```

> 💡 **注意:** この方法は一時的なもので、コマンドを実行するたびに指定する必要があります。

ビルドが成功すると、成果物は以下のディレクトリに保存されます。

```
tauri-app/src-tauri/target/release/bundle/
```

---

### Windows 向け `.exe` クロスビルド（GNU toolchain）

ビルドを実行する前に、`x86_64-pc-windows-gnu` ターゲットがインストールされているか確認します。

```bash
rustup target list --installed
```

もしリストに `x86_64-pc-windows-gnu` がなければ、以下のコマンドで追加してください。

```bash
rustup target add x86_64-pc-windows-gnu
```

準備ができたら、以下のコマンドでクロスビルドを実行します。

```bash
npm run tauri build -- --target x86_64-pc-windows-gnu
```

成果物は：

```
tauri-app/src-tauri/target/x86_64-pc-windows-gnu/release/bundle/nsis/
```

> ⚠ `.msi` は Linux ではビルド不可です（MSVC + WiX が必要）

---

### Windows ビルド時の WebView2 設定

Windows 向けにビルドする際、`WebView2` ランタイムがユーザーの環境にインストールされていない場合があります。
その対策として、`tauri-app/src-tauri/tauri.conf.json` の `bundle` セクションに以下の設定を追加することで、インストーラーに `WebView2` のダウンロードとインストールを含めることができます。

```json
"windows": {
  "webviewInstallMode": {
    "type": "downloadBootstrapper"
  }
}
```

これにより、アプリ実行時に `WebView2` がない場合でも自動でインストールが促され、ユーザー体験が向上します。

詳細は [Tauri 公式ドキュメント](https://v1.tauri.app/v1/guides/building/windows/#fixed-version) を参照してください。

---

## 💡 今後の拡張例

* Vue/React/Svelte によるSPA導入
* GitHub Actions による CI/CD 自動ビルド
* Pixi.js / Kaboom.js を用いた2Dゲーム開発
* Android/iOS 対応（予定）

---

## 📝 ライセンス

このテンプレートは MIT ライセンスのもと、自由に使用・改変できます。
