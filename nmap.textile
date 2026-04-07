Nmap 7.99SVN ( https://nmap.org )
***

使用方法: nmap [Scan Type(s)] [Options] {target specification}

TARGET SPECIFICATION:
  hostname、IP address、network などを指定できます。
  例: scanme.nmap.org, microsoft.com/24, 192.168.0.1; 10.0.0-255.1-254
  -iL <inputfilename>: host/network の一覧をファイルから読み込む
  -iR <num hosts>: ランダムに target を選択する
  --exclude <host1[,host2][,host3],...>: 対象から host/network を除外する
  --excludefile <exclude_file>: 除外対象の一覧をファイルから読み込む

HOST DISCOVERY:
  -sL: List Scan - scan は行わず、target を一覧表示するだけ
  -sn: Ping Scan - port scan を無効化する
  -Pn: すべての host を online とみなす -- host discovery をスキップする
  -PS/PA/PU/PY[portlist]: 指定 port に対して TCP SYN、TCP ACK、UDP、または SCTP discovery を行う
  -PE/PP/PM: ICMP echo、timestamp、netmask request discovery probe を行う
  -PO[protocol list]: IP Protocol Ping
  -n/-R: DNS resolution を行わない/常に行う [default: 場合による]
  --dns-servers <serv1[,serv2],...>: 使用する DNS server を指定する
  --system-dns: OS の DNS resolver を使用する
  --traceroute: 各 host までの hop path を追跡する

SCAN TECHNIQUES:
  -sS/sT/sA/sW/sM: TCP SYN/Connect()/ACK/Window/Maimon scan
  -sU: UDP Scan
  -sN/sF/sX: TCP Null、FIN、Xmas scan
  --scanflags <flags>: TCP scan flag をカスタマイズする
  -sI <zombie host[:probeport]>: Idle scan
  -sY/sZ: SCTP INIT/COOKIE-ECHO scan
  -sO: IP protocol scan
  -b <FTP relay host>: FTP bounce scan

PORT SPECIFICATION AND SCAN ORDER:
  -p <port ranges>: 指定した port のみ scan する
    例: -p22; -p1-65535; -p U:53,111,137,T:21-25,80,139,8080,S:9
  --exclude-ports <port ranges>: 指定した port を scan 対象から除外する
  -F: Fast mode - default scan より少ない port を scan する
  -r: port を順番に scan する - ランダム化しない
  --top-ports <number>: よく使われる上位 <number> 個の port を scan する
  --port-ratio <ratio>: 出現頻度が <ratio> より高い port を scan する

SERVICE/VERSION DETECTION:
  -sV: open port を probe して service/version 情報を特定する
  --version-intensity <level>: 0 (light) から 9 (すべての probe を試す) まで設定する
  --version-light: 可能性が高い probe のみに制限する (intensity 2)
  --version-all: すべての probe を試す (intensity 9)
  --version-trace: version scan の詳細な動作を表示する (debug 用)

SCRIPT SCAN:
  -sC: --script=default と同等
  --script=<Lua scripts>: <Lua scripts> には directory、script-file、または script-category を
           カンマ区切りで指定する
  --script-args=<n1=v1,[n2=v2,...]>: script に渡す引数を指定する
  --script-args-file=filename: NSE script 引数をファイルから読み込む
  --script-trace: 送受信したすべての data を表示する
  --script-updatedb: script database を更新する
  --script-help=<Lua scripts>: script の help を表示する
           <Lua scripts> には script-file または
           script-category をカンマ区切りで指定する

OS DETECTION:
  -O: OS detection を有効にする
  --osscan-limit: 有望な target のみに OS detection を制限する
  --osscan-guess: より積極的に OS を推定する

TIMING AND PERFORMANCE:
  <time> を取る option は秒単位です。値の末尾に 'ms' (milliseconds)、
  's' (seconds)、'm' (minutes)、'h' (hours) を付けることもできます (例: 30m)。
  -T<0-5>: timing template を設定する (値が高いほど高速)
  --min-hostgroup/max-hostgroup <size>: 並列 host scan group サイズ
  --min-parallelism/max-parallelism <numprobes>: probe の並列度
  --min-rtt-timeout/max-rtt-timeout/initial-rtt-timeout <time>: 
      probe の round trip time を指定する
  --max-retries <tries>: port scan probe の再送回数の上限を設定する
  --host-timeout <time>: この時間を超えた target はあきらめる
  --scan-delay/--max-scan-delay <time>: probe 間の delay を調整する
  --min-rate <number>: 1秒あたり最低 <number> packet 以上で送信する
  --max-rate <number>: 1秒あたり最大 <number> packet 以下で送信する

FIREWALL/IDS EVASION AND SPOOFING:
  -f; --mtu <val>: packet を fragment 化する (任意で MTU を指定)
  -D <decoy1,decoy2[,ME],...>: decoy を使って scan を隠す
  -S <IP_Address>: source address を spoof する
  -e <iface>: 指定した interface を使用する
  -g/--source-port <portnum>: 指定した source port を使用する
  --proxies <url1,[url2],...>: HTTP/SOCKS4 proxy 経由で接続を relay する
  --data <hex string>: 送信 packet にカスタム payload を追加する
  --data-string <string>: 送信 packet にカスタム ASCII string を追加する
  --data-length <num>: 送信 packet にランダム data を追加する
  --ip-options <options>: 指定した ip options を付けて packet を送信する
  --ttl <val>: IP time-to-live field を設定する
  --spoof-mac <mac address/prefix/vendor name>: MAC address を spoof する
  --badsum: 不正な TCP/UDP/SCTP checksum を持つ packet を送信する

OUTPUT:
  -oN/-oX/-oS/-oG <file>: scan 結果をそれぞれ normal、XML、s|<rIpt kIddi3、
     Grepable format で指定ファイルに出力する
  -oA <basename>: 主要な3つの format で同時に出力する
  -v: verbosity level を上げる (さらに上げるには -vv 以上を使用)
  -d: debugging level を上げる (さらに上げるには -dd 以上を使用)
  --reason: port がその state と判定された理由を表示する
  --open: open (または open の可能性がある) port のみ表示する
  --packet-trace: 送受信したすべての packet を表示する
  --iflist: host interface と route を表示する (debug 用)
  --append-output: 出力ファイルを上書きせず追記する
  --resume <filename>: 中断した scan を再開する
  --noninteractive: keyboard による runtime interaction を無効にする
  --stylesheet <path/URL>: XML output を HTML に変換するための XSL stylesheet を指定する
  --webxml: より portable な XML のために Nmap.Org の stylesheet を参照する
  --no-stylesheet: XML output に XSL stylesheet を関連付けない

MISC:
  -6: IPv6 scan を有効にする
  -A: OS detection、version detection、script scanning、traceroute を有効にする
  --datadir <dirname>: カスタム Nmap data file の場所を指定する
  --send-eth/--send-ip: raw ethernet frame または IP packet を使って送信する
  --privileged: user が完全な privileged 権限を持つものとして扱う
  --unprivileged: user が raw socket 権限を持たないものとして扱う
  -V: version number を表示する
  -h: この help summary page を表示する

EXAMPLES:
  nmap -v -A scanme.nmap.org
  nmap -v -sn 192.168.0.0/16 10.0.0.0/8
  nmap -v -iR 10000 -Pn -p 80

詳細な option と例については MAN PAGE (https://nmap.org/book/man.html) を参照してください
