# Fullscreen Web Viewer

フルスクリーンで指定したURLのWebページを開くAndroidアプリケーションです。

## 機能

- 指定したURLをフルスクリーンで表示
- ステータスバーとナビゲーションバーを自動非表示
- タッチでジェスチャーによるUI表示対応
- WebViewでJavaScript有効化
- インターネット接続対応

## セットアップ

### 1. URLの変更

`app/src/main/java/com/example/fullscreenwebviewer/MainActivity.kt` の以下の行を編集してください：

```kotlin
private val URL = "https://www.example.com" // 変更してください
```

### 2. ビルド

```bash
./gradlew build
```

### 3. インストール

```bash
./gradlew installDebug
```

## 必要な権限

- `android.permission.INTERNET` - インターネット接続
- `android.permission.ACCESS_NETWORK_STATE` - ネットワーク状態確認

## システム要件

- Android 5.0 (API Level 21) 以上
- 推奨：Android 8.0 (API Level 26) 以上

## アプリケーション設定

### 画面の向き

デフォルトでは横向き (`sensorLandscape`) に設定されています。
これを変更したい場合は、`AndroidManifest.xml` の以下の行を編集してください：

```xml
android:screenOrientation="sensorLandscape"
```

使用可能な値：
- `portrait` - 縦向き固定
- `landscape` - 横向き固定
- `sensorPortrait` - 縦向き（デバイスの向き検出）
- `sensorLandscape` - 横向き（デバイスの向き検出）
- `sensor` - 全方向対応

## WebView設定

`MainActivity.kt` の `setupWebView()` メソッドで、WebViewの各種設定が行われています：

- JavaScriptの有効化
- DOMストレージの有効化
- データベースの有効化
- ユーザージェスチャー不要のメディア再生

必要に応じてカスタマイズしてください。

## ビルド情報

- compileSdkVersion: 34
- minSdkVersion: 21
- targetSdkVersion: 34
- Kotlin version: 1.9.10

## ライセンス

MIT License
