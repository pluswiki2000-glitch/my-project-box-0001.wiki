# Google Public DNS・Cisco OpenDNS Home・Cloudflare DNS 比較

Google Public DNS、Cisco OpenDNS Home、Cloudflare DNSはいずれも無料で利用できるPublic Recursive DNS Resolverですが、設計思想やSecurity機能、Privacy Policyに違いがあります。

| DNSサービス | 主な特徴 |
|---|---|
| Google Public DNS | 名前解決の安定性、信頼性、CDNとの親和性 |
| Cisco OpenDNS Home | Domain Filtering、Security対策、管理機能 |
| Cloudflare DNS | Privacy保護、応答速度、暗号化DNS |

特にSecurityおよびNetwork Architectureの観点では、EDNS Client Subnet（ECS）、DNSSEC、DoH、DoT、Logging Policy、DNS Filteringの違いが重要です。

## 1. 機能比較一覧

2026年11月26日時点の前回答に基づく比較です。Cisco Umbrellaの有料サービスは比較対象から除外しています。

| 比較項目 | Google Public DNS | OpenDNS Home | Cloudflare DNS |
|---|---|---|---|
| 利用料金 | 無料 | 無料 | 無料 |
| Anycast | 対応 | 対応 | 対応 |
| IPv6 | 対応 | 対応 | 対応 |
| DNSSEC Validation | 対応 | 対応 | 対応 |
| EDNS Client Subnet | 対応 | 対応 | 原則送信しない |
| DoH | 対応 | 対応 | 対応 |
| DoT | 対応 | 対応 | 対応 |
| DNSCrypt | 非対応 | 対応 | 非対応 |
| ODoH | 非対応 | 非対応 | 対応 |
| Phishing Domain Block | 原則なし | あり | 専用Resolverで対応 |
| Malware Domain Block | 原則なし | 基本的な保護 | 専用Resolverで対応 |
| Content Filtering | なし | あり | 限定的 |
| Custom Allowlist / Blocklist | なし | あり | なし |
| ユーザー登録 | 不要 | カスタマイズ時に必要 | 不要 |
| 管理Dashboard | なし | あり | なし |
| ユーザー向けDNS統計 | なし | あり | なし |
| Privacy保護 | 重視 | 管理機能を重視 | 特に重視 |

OpenDNSについては、Home固有の技術仕様が十分に公開されていない項目があるため、一部は共通Resolver基盤であるCisco Umbrellaの公開仕様も参考にしています。

## 2. DNS ServerのIPアドレス

| DNSサービス | IPv4 Primary | IPv4 Secondary | IPv6 Primary | IPv6 Secondary |
|---|---|---|---|---|
| Google Public DNS | `8.8.8.8` | `8.8.4.4` | `2001:4860:4860::8888` | `2001:4860:4860::8844` |
| Cisco OpenDNS Home | `208.67.222.222` | `208.67.220.220` | `2620:119:35::35` | `2620:119:53::53` |
| Cloudflare DNS | `1.1.1.1` | `1.0.0.1` | `2606:4700:4700::1111` | `2606:4700:4700::1001` |

## 3. 各DNSサービスのメリット・デメリット

### Google Public DNS — 8.8.8.8

**メリット**

- Googleの大規模なGlobal Infrastructureを利用できる。
- 大規模なDNS Cacheによる効率的な名前解決。
- ECSによってCDNやGSLBの接続先を最適化できる。
- DNSSEC Validation、DoH、DoTに対応している。
- Domain Filteringが原則ないため、False Positiveによる名前解決障害が発生しにくい。

**デメリット**

- MalwareやPhishing Domainを遮断するProtective DNSとしては設計されていない。
- ECSによってClientのSubnet情報がAuthoritative DNSに通知される場合がある。
- Client IPアドレスとDNS Queryを含むTemporary Logが保存される。
- 匿名化されたDNS Query情報がPermanent Logとして保存される。
- 個別のFiltering Policyを設定できない。

**適した用途：** 安定した名前解決、CDN接続の最適化、Filteringの影響を受けたくない検証環境。

[Google Public DNS 公式サイト](https://developers.google.com/speed/public-dns)

### Cisco OpenDNS Home — 208.67.222.222

**メリット**

- Phishing Domainに対するBlocking機能。
- 50種類以上のCategoryによるContent Filtering。
- Custom Allowlist / Blocklistを設定できる。
- DashboardからFiltering Policyを管理できる。
- DNS Queryの統計情報を確認できる。
- DNSCryptにも対応している。

**デメリット**

- FilteringによるFalse Positiveが発生する可能性がある。
- 個別Policyを適用するにはAccount登録とPublic IPアドレスの登録が必要。
- Dynamic IP環境では登録IPアドレスの更新管理が必要。
- CGNAT環境ではPublic IPアドレスによるPolicy識別が難しい。
- Privacy保護を最優先としたResolverではない。
- 無料版では端末単位・ユーザー単位の詳細な管理が困難。
- 有料のCisco Umbrellaと同等のThreat Protection機能が提供されるわけではない。

**適した用途：** 家庭内NetworkのSecurity強化、Content Filtering、DNSレベルのアクセス制御。

[OpenDNS Home 公式サイト](https://www.opendns.com/home-internet-security/)

### Cloudflare DNS — 1.1.1.1

**メリット**

- Privacyを重視したLogging Policy。
- ECSを原則Authoritative DNSへ送信しない。
- DNSSEC Validation、DoH、DoTに対応している。
- ODoH（Oblivious DNS over HTTPS）に対応している。
- 大規模なGlobal Anycast Networkを利用できる。
- Malware Blocking専用Resolverを無料で利用できる。
- Account登録なしでSecurity Filteringを利用できる。

**デメリット**

- ECSを利用しないため、一部のCDN環境では接続先の最適化精度が低下する可能性がある。
- 通常の`1.1.1.1`にはMalware Blocking機能がない。
- OpenDNS HomeのようなCustom Filtering機能がない。
- DNS Queryの統計を確認するDashboardがない。
- DNS Query Type `ANY`はサポートしていない。

**適した用途：** Privacy保護、一般家庭での名前解決、手軽なMalware Domain Blocking。

[Cloudflare DNS 公式サイト](https://developers.cloudflare.com/1.1.1.1/)

## 4. Privacy Policy・Loggingの比較

| 比較項目 | Google | OpenDNS Home | Cloudflare |
|---|---|---|---|
| Client IPの記録 | あり | あり | 原則匿名化 |
| DNS Queryの記録 | あり | あり | あり |
| 一時Logの保存期間 | 24～48時間 | 明確な期間を確認できず | 原則25時間以内 |
| 匿名化・集約データの長期保存 | あり | あり得る | あり |
| Client Subnetの外部通知 | あり | あり | 原則なし |
| DNS統計情報のユーザー提供 | なし | あり | なし |

### GoogleとCloudflareのLoggingの違い

```mermaid
flowchart TD
    G[Google: Client IP + DNS Query] --> GT[Temporary Log: 24～48時間保存]
    GT --> GA[IPアドレスの削除・地域情報への置換]
    GA --> GP[Permanent Log: 匿名化されたQuery情報を長期保存]
    C[Cloudflare: Client IP + DNS Query] --> CA[IPアドレスの匿名化]
    CA --> CL[Public Resolver Log: 原則25時間以内に削除]
    CL --> CG[Aggregated Data: 集約統計の長期保存の場合あり]
```

ただし、Cloudflareも完全なNo-Log DNSではありません。Network Troubleshootingや攻撃緩和を目的とした最大0.05%のPacket Samplingなどの例外があります。

Googleについても、Public DNSで収集した個人情報をTargeted Advertisingに利用しないことを明記しています。Securityや不正利用への対応では、一時Logを48時間以上保存する場合があります。

Cloudflareは2026年4月にも、第三者によるPrivacy Policyの遵守状況に関する検証結果を公開しています（前回答の記述）。

Privacy Policy：

- [Google Public DNS](https://developers.google.com/speed/public-dns/privacy)
- [Cisco Privacy Statement](https://www.cisco.com/c/en/us/about/legal/privacy-full.html)
- [Cloudflare Public DNS Resolver](https://developers.cloudflare.com/1.1.1.1/privacy/public-dns-resolver/)

## 5. EDNS Client Subnet（ECS）の比較

```mermaid
flowchart TD
    C[Client: 203.0.113.123] --> G[Google: 8.8.8.8]
    C --> O[OpenDNS: 208.67.222.222]
    C --> F[Cloudflare: 1.1.1.1]
    G -->|ECS: 203.0.113.0/24| A[Authoritative DNS / CDN / GSLB]
    O -->|ECS: 203.0.113.0/24| A
    F -->|原則Subnet非通知| A
```

ECS対応のAuthoritative DNSへQueryを送信する場合の概念図です。

| 評価項目 | Google | OpenDNS | Cloudflare |
|---|---|---|---|
| ECSによるCDN最適化 | ○ | ○ | ― |
| Client Subnetの秘匿性 | △ | △ | ◎ |
| ECSに起因するCache細分化 | あり | あり | 原則なし |

CloudflareではECSを使用しなくても、AnycastによってClientにネットワーク的に近いResolverに接続できるため、通常は十分なCDN最適化が期待できます。

ただし、AnycastによるResolverの選択とCDNの接続先選択は別の仕組みであるため、必ず最適なCDNが選択されるとは限りません。

## 6. CloudflareのMalware Blocking機能

Cloudflareは用途別に3種類のPublic DNS Resolverを提供しています。

| 用途 | Primary | Secondary | Malware / Phishing | Adult Content |
|---|---|---|---|---|
| Standard DNS | `1.1.1.1` | `1.0.0.1` | なし | なし |
| Malware Blocking | `1.1.1.2` | `1.0.0.2` | あり | なし |
| Malware + Adult Content Blocking | `1.1.1.3` | `1.0.0.3` | あり | あり |

遮断対象となるDomainに対するA Queryでは、Cloudflareは実際のIPアドレスの代わりに`0.0.0.0`を応答します。

### DoH・DoT接続先一覧

| DNSサービス | DoH URL | DoT Hostname |
|---|---|---|
| Google | `https://dns.google/dns-query` | `dns.google` |
| OpenDNS | `https://doh.opendns.com/dns-query` | `dns.opendns.com` |
| Cloudflare Standard | `https://cloudflare-dns.com/dns-query` | `one.one.one.one` |
| Cloudflare Malware | `https://security.cloudflare-dns.com/dns-query` | `security.cloudflare-dns.com` |
| Cloudflare Family | `https://family.cloudflare-dns.com/dns-query` | `family.cloudflare-dns.com` |

## 7. Security機能の違い

DNSSEC、DoH、DoT、DNS Filteringは、それぞれ異なる脅威に対するControlです。

| 脅威・攻撃 | DNSSEC | DoH / DoT | DNS Filtering |
|---|:---:|:---:|:---:|
| DNS Cache Poisoning | ○ | △ | × |
| Client～Resolver間の盗聴 | × | ○ | × |
| Client～Resolver間の改ざん | △ | ○ | × |
| DNS Response Forgery | ○ | ○※ | × |
| Phishing Domainへの接続 | × | × | ○ |
| Malware配布Domainへの接続 | × | × | ○ |
| 既知のC2 Domainへの接続 | × | × | ○ |
| IPアドレス直接指定によるC2通信 | × | × | × |
| DNS Tunneling | × | × | △ |

※DoH・DoTによる保護範囲はClient～Recursive Resolver間です。DNSSECによる保護も署名済みレコードが対象です。DNS Filteringによる遮断はThreat IntelligenceやBlocklistの精度に依存します。

例えばGoogle Public DNSがDNSSEC Validationを実施していたとしても、Malware配布サイトのDomain自体が正しくDNSSEC署名されていれば、正常な名前解決結果が返されます。

**DNS情報の真正性と接続先の安全性は別物です。**

## 8. DNS応答速度の比較方法

3サービスとも高速なResolverですが、実際の応答速度はISPのPeering、BGP Routing、Anycast拠点、Cache Hit Rate、Query対象のDomainなどによって変化します。

日本国内でも利用するISPによって結果が異なるため、一概にどのDNSが最速とは断定できません。

Kali Linux環境であれば、以下のBash Scriptで簡易比較ができます。

```bash
#!/bin/bash

for dns in 8.8.8.8 208.67.222.222 1.1.1.1; do
    echo "=== DNS Server: $dns ==="

    for domain in google.com amazon.co.jp \
        yahoo.co.jp microsoft.com cloudflare.com; do

        echo -n "$domain : "

        dig @"$dns" "$domain" A +tries=1 +time=3 |
            awk '/Query time:/ {print $4 " ms"}'
    done

    echo
done
```

より正確に比較する場合は、Query回数を増やし、平均値だけでなくMedian、P95、P99、Timeout Rate、SERVFAIL Rateも比較するとよいでしょう。

なお、このScriptは通常のDNS Queryを比較する簡易テストであり、DoH・DoTのLatencyやCold Cache、CDN接続後の通信性能までは評価していません。

外部の測定結果については、[DNSPerf](https://www.dnsperf.com/)も参考になります。

## 9. 実際に導入する場合の注意点

### 異なるFiltering PolicyのDNSを混在させない

**推奨しない構成**

| 設定 | DNS Server | Filtering |
|---|---|---|
| Primary | `1.1.1.2` | あり |
| Secondary | `8.8.8.8` | なし |

OSやResolverの実装によってはSecondary DNSにもQueryが送信されるため、Filteringを回避してしまう可能性があります。

**推奨構成**

| 設定 | DNS Server | Filtering |
|---|---|---|
| Primary | `1.1.1.2` | あり |
| Secondary | `1.0.0.2` | あり |

同一のFiltering Policyを維持できます。

異なるDNS事業者を利用することで可用性を高める設計自体は有効ですが、Security Policyの整合性を考慮する必要があります。

また、OpenDNS HomeについてはIPv6 Resolver経由でCustom Content Filteringが適用されないという制約が報告されています。現行環境で利用する場合は、IPv4・IPv6それぞれでFilteringの動作確認が必要です。

## 10. 総合評価

以下は公式Benchmarkではなく、公開されている機能やPrivacy Policyに基づく相対評価です（5段階）。

| 評価項目 | Google | OpenDNS | Cloudflare |
|---|---:|---:|---:|
| 名前解決の基盤 | 5 | 5 | 5 |
| Privacy保護 | 3 | 2 | 5 |
| CDN最適化機能 | 5 | 5 | 4 |
| 脅威Domain遮断 | 0 | 3 | 4 |
| Filteringの柔軟性 | 0 | 5 | 2 |
| 暗号化DNSの充実度 | 4 | 4 | 5 |
| 管理・統計機能 | 0 | 5 | 0 |
| 導入・運用の容易さ | 5 | 3 | 5 |

Cloudflareの評価にはMalware Blocking専用Resolverも含めています。実際の脅威検知率や応答速度を測定した評価ではありません。

## 11. おすすめのDNS選択

| 用途 | 推奨DNS |
|---|---|
| 自宅の通常利用 | Cloudflare `1.1.1.2` |
| Privacy最優先 | Cloudflare `1.1.1.1` + DoH / DoT |
| Malware・Phishing対策 | Cloudflare `1.1.1.2` |
| CDN接続の最適化 | Google `8.8.8.8` |
| 家庭内の詳細なDomain Filtering | OpenDNS Home |
| DNS Queryの統計確認 | OpenDNS Home |
| Security検証・Troubleshooting | GoogleまたはCloudflare Standard |

Windows 11をHost OSとして、VMware Workstation Pro上のKali LinuxでSecurity学習を行っている環境であれば、以下のように使い分けることもおすすめします。

```mermaid
flowchart TD
    subgraph H[Windows 11 Pro - Host]
        W[Cloudflare Malware Blocking + DoH: 1.1.1.2 / 1.0.0.2]
        subgraph V[VMware Workstation Pro]
            K[Kali Linux - Guest VM]
            K --> G[Google Public DNS: 8.8.8.8 / 8.8.4.4]
        end
    end
```

Host OSでは脅威Domainを遮断し、検証用VMではDNS Filteringによる検証結果への影響を抑える構成例です。VPN接続時のDNSやLab固有のDNS設定は優先してください。

Security学習環境においては、Threat Intelligenceで検知されるDomainの調査など、Filteringによって本来のDNS応答が取得できなくなるケースがあるためです。実際のMalware分析では、別途Network Isolationも必要になります。

なお、今回の3サービス以外も選択肢に含めてよいのであれば、**Quad9（9.9.9.9）**もおすすめです。非営利団体によって運営され、Threat Intelligenceに基づく悪意のあるDomainの遮断とPrivacy保護を重視したPublic DNSです。

Securityを最優先にするのであれば、Cloudflare Malware BlockingとQuad9についても比較する価値があります。

[Quad9 公式サイト](https://www.quad9.net/)

---

※本資料は前回答をMarkdownに変換したものです。機能仕様等の再検証は行っていません。図はMermaid形式、評価グラフは比較表に変換しています。
