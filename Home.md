Welcome to the jawsdays2017 wiki!

# 設定
## パーマリンク設定
/archives/%post_id%  
↑  
永代供養対策

## ディスカッション設定

### 投稿のデフォルト設定
全部チェック外す


# テーマ
JAWS DAYS

## サイトアイコン

外観＞カスタマイズ＞サイト基本情報

## ウィジェット
HOMEの下３カラムのウィジェット

1. 最近の投稿ウィジェット  
タイトル:News  
表示する投稿数:任意（TwitterやFacebookと合うように）  
投稿日を表示しますか:チェックを入れる  

2. Twitterタイムライン（Jetpack）  
タイトル:Twitter  
高さ:任意  
ウィジェットタイプ:プロフィール  
Twitter ユーザー名: jawsdays

3. Facebook ページププラグイン（Jetpack）  
タイトル：Facebook  
Facebook ページ URL: https://www.facebook.com/jawsdays/

## 外観＞メニュー

適宜設定

# プラグイン

mu-plugins で強制的に有効化ているプラグインあり

- Advanced Custom Fields
- Contact Form 7
- Flamingo
- JAWSDAYS Setting
- Jetpack by WordPress.com : WordPress.com アカウントと連携すること
- Login LockDown
- Nginx Cache Controller
- Simple Map
- Simple Page Ordering
- Simple Post Type Permalinks
- WP BASIC Auth : サイト公開前にBasic認証を書けておく。公開後は無効化
- WP Multibyte Patch
- WP Total Hacks
- Yoast SEO

## 各プラグインの設定

### Jetpack

有効化モジュール

- General
- Engagement
    - サイト統計情報 : スマイル にチェックを入れておく
    - 共有 : 有効化済みのサービスにボタンを使うSNSサービスを入れておく。ボタンのスタイルは公式ボタン、ボタン表示は投稿、固定ページ、セッション、サポーター。Twitterサイトタグもjawsdaysアカウントを入れておく
    - パブリサイズ : JAWS DAYS の TwitterアカウントとFacebookページを連動しておく
    - 拡張配信: サイト公開後
- Security
    - プロテクト
- Appearance
    - タイルギャラリー : 任意
    - 追加サイドバーウィジェット
- Writing
    - WP.me 短縮リンク
    - ショートコード埋め込み
    - Markdown

### WP Total Hacks

- "wlwmanifest" と "xmlrpc" の自動削除 を有効化
- #more アンカーの削除 を有効化
- 抜粋から、[...] を削除 を有効化
- すべてのピンバックを拒否 を有効化
- Google Analytics : コードを入力の上「ログインユーザーには無効にする。」にチェック
- ウェブマスターツールの認証 : Googleサーチコンソール（旧ウェブマスターツール）の meta の content 入れておく
- リビジョンコントロール：10
- セルフピンバックを停止 を有効化
- ページに抜粋を追加 を有効化
- 下書きページヘの子ページ作成を許可 を有効化

# Simple Map

Google Maps APIキー を入れておく

### Yoast SEO

設定をエクスポートできるので、永代供養前に書きだしておく
