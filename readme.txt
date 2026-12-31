
=== NExT AddToAny Block Widget ===

Contributors:      WordPress Telex
Tags:              block, addtoany, social sharing, widget
Tested up to:      6.8
Stable tag:        0.2.3
License:           GPLv2 or later
License URI:       https://www.gnu.org/licenses/gpl-2.0.html

AddToAny共有ボタンをブロックエディタで配置できるようにするブロックです。

== Description ==

このブロックは、AddToAnyプラグインのウィジェット機能をブロックエディタで使えるようにします。

**主な機能:**

* AddToAnyの共有ボタンを任意の場所に配置可能
* ウィジェットと同じ機能をブロックとして利用
* ボタンのカスタマイズオプション（サイズ、スタイル）
* レスポンシブ対応

**使い方:**

1. AddToAnyプラグインがインストール・有効化されていることを確認
2. ブロックエディタで「AddToAny Widget」ブロックを追加
3. インスペクターでボタンのスタイルとサイズを設定

**注意事項:**

このブロックを使用するには、AddToAnyプラグイン（https://ja.wordpress.org/plugins/add-to-any/）が有効化されている必要があります。

== Installation ==

1. `/wp-content/plugins/next-addtoany-block`ディレクトリにプラグインファイルをアップロード、またはWordPressのプラグイン画面から直接インストール
2. WordPressの「プラグイン」画面でプラグインを有効化
3. AddToAnyプラグインが有効化されていることを確認
4. ブロックエディタで「AddToAny Widget」ブロックを使用

== Frequently Asked Questions ==

= AddToAnyプラグインは必須ですか？ =

はい、このブロックはAddToAnyプラグインの機能を利用するため、AddToAnyプラグインがインストール・有効化されている必要があります。

= どのような共有ボタンが表示されますか？ =

AddToAnyプラグインの設定に基づいた共有ボタンが表示されます。ボタンの種類はAddToAnyの設定画面でカスタマイズできます。

= ブロックエディタ以外でも使えますか？ =

このブロックはブロックエディタ専用です。クラシックエディタをお使いの場合は、AddToAnyの標準ウィジェットをご利用ください。

== Screenshots ==

1. ブロックエディタでのAddToAny Widgetブロック
2. インスペクターでの設定オプション
3. フロントエンドでの表示例

== Changelog ==

= 0.2.3 =
* CI: WordPress 最新版を API で取得してテストするよう変更

= 0.2.2 =
* セキュリティ: 開発用依存パッケージ（PHP_CodeSniffer / WPCS / npm 開発ツール）の既知の脆弱性を修正（プラグイン本体の動作に変更はありません）

= 0.2.1 =
* ビルドに block.json / render.php が含まれず、ブロックエディタにブロックが表示されない不具合を修正
* ブロックのCSSクラス名が実際の登録名と一致せず、スタイルが適用されない不具合を修正

= 0.2.0 =
* テキストドメインの不整合を修正（telex-addtoany-block → next-addtoany-block）
* CI（GitHub Actions: phpcs / PHPUnit / Plugin Check）とタグリリースの自動化を追加

= 0.1.0 =
* 初回リリース
* AddToAnyウィジェット機能のブロック化
* ボタンサイズとスタイルのカスタマイズオプション

== Upgrade Notice ==

= 0.2.2 =
開発用依存パッケージのセキュリティ更新です。プラグインの動作に変更はありません。

= 0.2.1 =
ブロックがエディタに表示されない不具合の修正です。更新を推奨します。

= 0.2.0 =
不具合修正（テキストドメイン）と開発・リリース環境の整備を含む更新です。

= 0.1.0 =
初回リリース版です。
