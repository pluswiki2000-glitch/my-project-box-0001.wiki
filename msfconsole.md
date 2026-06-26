msf > help

Core Commands（基本コマンド）
=============================

    Command           Description
    -------           -----------
    ?                 ヘルプメニューを表示
    banner            素晴らしい Metasploit のバナーを表示
    cd                カレントワーキングディレクトリを変更
    color             カラー表示の有効/無効を切り替え
    connect           ホストと通信（コネクションを確立）
    debug             デバッグに有用な情報を表示
    exit              コンソールを終了
    features          有効化可能な、未リリースの新機能リストを表示
    get               コンテキスト固有の変数（context-specific variable）の値を取得
    getg              グローバル変数（global variable）の値を取得
    grep              他のコマンドの出力を grep（正規表現検索）
    help              ヘルプメニューを表示
    history           コマンドの履歴を表示
    load              フレームワークのプラグイン（framework plugin）をロード
    quit              コンソールを終了
    repeat            一連のコマンドを繰り返し実行
    route             セッション（session）経由でトラフィックをルーティング
    save              アクティブなデータストア（datastore）を保存
    sessions          セッション一覧のダンプおよびセッションに関する情報を表示
    set               コンテキスト固有の変数（context-specific variable）に値を設定
    setg              グローバル変数（global variable）に値を設定
    sleep             指定された秒数、何もせずに待機
    spool             コンソールの出力を画面だけでなくファイルにも書き込み
    threads           バックグラウンドスレッド（background threads）の表示および操作
    tips              生産性を向上させる便利なヒントの一覧を表示
    unload            フレームワークのプラグイン（framework plugin）をアンロード
    unset             1つ以上のコンテキスト固有の変数（context-specific variable）を未設定にする
    unsetg            1つ以上のグローバル変数（global variable）を未設定にする
    version           フレームワークおよびコンソールライブラリのバージョン番号を表示


Module Commands（モジュールコマンド）
=====================================

    Command           Description
    -------           -----------
    advanced          1つ以上のモジュールの詳細オプション（advanced options）を表示
    back              現在のコンテキストから戻る
    clearm            モジュールスタック（module stack）をクリア
    favorite          モジュールをお気に入りリスト（favorite modules）に追加
    favorites         お気に入りモジュールのリストを出力（`show favorites` のエイリアス）
    info              1つ以上のモジュールに関する詳細情報を表示
    listm             モジュールスタック（module stack）の一覧を表示
    loadpath          指定されたパスからモジュールを検索してロード
    options           グローバルオプション、または1つ以上のモジュールのオプションを表示
    popm              モジュールスタックから最新のモジュールをポップしてアクティブにする
    previous          前回ロードされたモジュールを現在のモジュールとして設定
    pushm             アクティブなモジュールまたはモジュールのリストをモジュールスタックにプッシュ
    reload_all        定義されたすべてのモジュールパスからすべてのモジュールを再ロード
    search            モジュール名および説明を検索
    show              指定されたタイプ（型）のモジュール、またはすべてのモジュールを表示
    use               名前または検索キーワード/インデックスを指定してモジュールを操作


Job Commands（ジョブコマンド）
==============================

    Command           Description
    -------           -----------
    handler           ペイロードハンドラー（payload handler）をジョブとして開始
    jobs              ジョブ（jobs）の表示および管理
    kill              ジョブを終了（キル）
    rename_job        ジョブの名前を変更


Resource Script Commands（リソーススクリプトコマンド）
======================================================

    Command           Description
    -------           -----------
    makerc            起動以降に入力されたコマンドをファイルに保存
    resource          ファイルに保存されているコマンドを実行


Database Backend Commands（データベースバックエンドコマンド）
===========================================================

    Command           Description
    -------           -----------
    analyze           特定のIPアドレスまたはアドレス範囲に関するデータベース情報を分析
    certs             データベース内の Pkcs12 証明書バンドルの一覧を表示
    db_connect        既存のデータサービス（data service）に接続
    db_disconnect     現在のデータサービス（data service）から切断
    db_export         データベースの内容を含むファイルをエクスポート
    db_import         スキャン結果ファイルをインポート（ファイル形式は自動検出）
    db_nmap           nmap を実行し、その出力を自動的に記録
    db_rebuild_cache  データベースに保存されたモジュールキャッシュを再構築（非推奨/deprecated）
    db_remove         保存されているデータサービスのエントリを削除
    db_save           現在のデータサービス接続をデフォルトとして保存（起動時に自動再接続）
    db_stats          データベースの統計情報を表示
    db_status         現在のデータサービス（data service）のステータスを表示
    hosts             データベース内のすべてのホスト（hosts）を一覧表示
    klist             データベース内の Kerberos チケットを一覧表示
    loot              データベース内のすべての戦利品（loot）を一覧表示
    notes             データベース内のすべての注記（notes）を一覧表示
    services          データベース内のすべてのサービス（services）を一覧表示
    vulns             データベース内のすべての脆弱性（vulnerabilities）を一覧表示
    workspace         データベースのワークスペース（workspaces）を切り替え


Credentials Backend Commands（認証情報バックエンドコマンド）
===========================================================

    Command           Description
    -------           -----------
    creds             データベース内のすべての認証情報（credentials）を一覧表示


Developer Commands（開発者用コマンド）
======================================

    Command           Description
    -------           -----------
    edit              現在のモジュールまたはファイルを好みのエディタで編集
    irb               現在のコンテキストで対話型 Ruby シェル（irb）を起動
    log               可能であれば framework.log を末尾までページングして表示
    pry               現在のモジュールまたは Framework 上で Pry デバッガを起動
    reload_lib        指定されたパスから Ruby ライブラリファイルを再ロード
    time              特定のコマンドの実行にかかる時間を計測


DNS Commands（DNSコマンド）
===========================

    Command           Description
    -------           -----------
    dns               Metasploit の DNS 解消（DNS resolving）動作を管理

特定のコマンドに関する詳細情報は、 <command> -h または help <command> を使用してください。


msfconsole
==========

`msfconsole` は、Metasploit Framework への主要なインターフェースです。ここには
非常に多くの機能が関わってきます。恐れ入りますが、しばらくお待ちいただき、このスペースにご注目ください！

範囲（Ranges）とリスト（Lists）の構築
-----------------------------------

オブジェクトのリストを受け取る多くのコマンドやオプションでは、各オブジェクトを
手動で列挙するのを避けるために「範囲（Ranges）」を使用できます。すべての範囲は、指定した値そのものを含みます（inclusive）。

### IDの範囲

IDのリストを受け取るコマンドでは、範囲指定が役立ちます。個々のIDは `,` （スペースなし）で
区切る必要があり、範囲は `-` または `..` のいずれかで表現できます。

### IPのアドレス範囲

IPアドレスの範囲を指定する方法はいくつかあり、これらを混在させることも可能です。
最初の方法は、単に ` ` (ASCII スペース) で区切られたIPのリストで、オプションとして `,` を付けることもできます。
次の方法は、`開始アドレス-終了アドレス` の形式（例: `127.0.1.44-127.0.2.33`）で2つの完全なIPアドレスを指定する方法です。
CIDR 表記も使用できますが、RFCとは異なり、Metasploitには `127/8` ではなく `127.0.0.0/8` のように完全なアドレスを渡す必要があります。
さらに、ネットマスク（netmask）をドメイン名と組み合わせて使用し、ターゲットにするブロックを動的に名前解決することもできます。
これらの手法はすべて IPv4 と IPv6 アドレスの両方で機能します。IPv4 アドレスは、[NMAPターゲット指定](https://nmap.org/book/man-target-specification.html) にある特別なオクテット範囲（octet ranges）を使って指定することも可能です。

### 例（Examples）

最初のセッションを終了する：

    sessions -k 1

実行中の余分なジョブをいくつか停止する：

    jobs -k 2-6,7,8,11..15

一連のIPアドレスをチェックする：

    check 127.168.0.0/16, 127.0.0-2.1-4,15 127.0.0.255

IPv6ホストのセットをターゲットにする：

    set RHOSTS fe80::3990:0000/110, ::1-::f0f0

名前解決されたドメイン名からブロック（ネットワーク帯）をターゲットにする：

    set RHOSTS www.example.test/24