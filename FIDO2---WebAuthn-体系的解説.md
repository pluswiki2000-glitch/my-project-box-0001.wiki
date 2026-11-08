FIDO2（Fast IDentity Online 2）および WebAuthn（Web Authentication API）は、従来の共有シークレット（パスワードや共有対称鍵）を廃止し、**公開鍵暗号方式（Public Key Cryptography）**を基盤として設計された標準認証フレームワークです。

特に、認証情報がアクセス先ドメインに不可分に紐づく**「Origin Binding（ドメインバインディング）」**構造を備えており、近年の高度なフィッシング攻撃（AiTM / リバースプロキシ型フィッシング）を原理的に無力化する**「Phishing-Resistant MFA（フィッシング耐性MFA）」**の中核技術として位置付けられています。

---

## 1. 全体像と構成要素（FIDO2 = WebAuthn + CTAP2）

FIDO2は単一の技術ではなく、ブラウザ側のAPI仕様とハードウェア間の通信プロトコルの総称です。

```
+-----------------------------------------------------------------------+
|                              FIDO2                                    |
|                                                                       |
|   +-------------------------------+   +---------------------------+   |
|   |           WebAuthn            |   |          CTAP2            |   |
|   |  (Web Authentication API)     |   | (Client to Authenticator  |   |
|   |                               |   |       Protocol 2)         |   |
|   |  ブラウザ/OS <--> Webサーバー  |   |  ブラウザ/OS <--> 認証器  |   |
|   |  (W3C 標準仕様)               |   |  (FIDO Alliance 標準仕様) |   |
|   +-------------------------------+   +---------------------------+   |
+-----------------------------------------------------------------------+
```

1. **WebAuthn (W3C 標準):**
   * WebブラウザがWebサーバー（Relying Party: RP）と対話し、資格情報の生成や署名検証を安全に行うためのJavaScript API。
2. **CTAP2 (Client to Authenticator Protocol 2 / FIDO Alliance 標準):**
   * PCやスマートフォン（Client）が、外付けのセキュリティキー（YubiKey等）や端末内蔵の生体認証機構（Touch ID, Windows Hello等）とUSB / NFC / BLE経由で通信するためのバイナリプロトコル。
3. **Authenticator（認証器）の分類:**
   * **Platform Authenticator（内蔵型）:** Touch ID、Face ID、Windows Helloなど、端末に組み込まれたTPM/セキュアエレメントを利用。
   * **Roaming / External Authenticator（外部型）:** YubiKeyなどのUSBドングル、NFC/BLEセキュリティキー。

---

## 2. コア概念：Origin Binding（ドメイン結びつき）の仕組み

FIDO2/WebAuthnが従来の認証方式（SMS-OTP、TOTP等）と決定的に異なる点は、**認証情報（公開鍵・秘密鍵ペア）がアクセス中のドメイン（RP ID: Relying Party Identifier）に暗号的・物理的にバインドされている点**です。

### 鍵生成と署名の流れ

```
[利用者] ──(アクセス)──> [ブラウザ / OS] ──(CTAP2)──> [Authenticator] ──(検証)──> [RP サーバー]
                              │                             │
                              │ アドレスバーのFQDNを取得    │
                              ▼                             ▼
                      RP ID: "bank.com"            "bank.com"用秘密鍵
                                                   (他ドメイン呼出不可)
```

1. **登録時（Registration）:**
   * ユーザーが `https://bank.com` にアクセス。
   * ブラウザがアドレスバーから **RP ID (`bank.com`)** を自動取得し、認証器へ渡す。
   * 認証器内で鍵ペアが生成され、**秘密鍵は `bank.com` のスコープ内に厳密に格納・バインド**される。
   * 公開鍵のみが `bank.com` サーバーに送信され、DBに保存される。
2. **認証時（Authentication）:**
   * サーバーからランダムな `Challenge` が送信される。
   * ブラウザは現在のアクセス先ドメイン（RP ID）を特定し、認証器に「このRP ID用の秘密鍵で署名せよ」と指示。
   * 認証器は**合致するRP IDの秘密鍵のみを内部で選択**し、署名（Signature）を生成。
   * 秘密鍵そのものは端末外（ブラウザやネットワーク上）へ一切出力されない。

---

## 3. なぜリバースプロキシ型フィッシング（AiTM）を完全に防げるのか？

従来の多要素認証（TOTPやPush通知）は、攻撃者が用意した偽中継サイト（Evilginx等）にユーザーがパスコードを入力してしまうと、その通信を正規サーバーに転送されてセッションを奪われます（Adversary-in-the-Middle）。

FIDO2/WebAuthnは、**人間ではなく「ブラウザ」がドメインを機械的に照合**するため、騙される余地がありません。

```
【攻撃シナリオ: 偽サイト (evil-bank.com) に誘導された場合】

1. 攻撃者が偽サイト (https://evil-bank.com) へ誘導。
2. 偽サイトは、正規銀行 (bank.com) から取得した Challenge をユーザーのブラウザへ中継。
3. ブラウザが自動判定:
   ・現在のアドレスバーは「evil-bank.com」
   ・認証器に対し「evil-bank.com の秘密鍵で署名せよ」と要求。
4. 阻止メカニズム（2重の防壁）:
   [防壁1: 認証器側での失敗]
   ・認証器内に「evil-bank.com」用の秘密鍵は存在しないため、エラーとなり署名処理が即中断。
   
   [防壁2: サーバー側での検証失敗]
   ・仮にユーザーが偽サイト用のアカウントを作らされ署名したとしても、
     偽サイトがそれを本物の bank.com に転送した段階で、
     本物サーバーは ClientDataJSON 内の origin が「evil-bank.com」であることを検知し即座に破棄。
```

結果として、**ユーザーが偽サイトであることに全く気付いていなくても、通信レベルで認証が絶対に成立しません。**

---

## 4. 従来のMFAとの比較マトリクス

| 認証方式 | フィッシング耐性<br>(Phishing Resistance) | リプレイ攻撃耐性<br>(Replay Attack) | 導入・運用コスト | 特徴・弱点 |
| :--- | :---: | :---: | :---: | :--- |
| **SMS / 音声通話 OTP** | **×（脆弱）** | △ | 低 | SIMスワップ、SS7脆弱性、AiTMフィッシングに極めて脆弱。 |
| **アプリ生成 TOTP**<br>(Google Authenticator等) | **×（脆弱）** | ○ | 低 | ユーザーが画面上の数字をフィッシング画面に入力してしまうため破られる。 |
| **Push通知型 MFA**<br>(Microsoft Authenticator等) | **×（脆弱）** | ○ | 中 | MFA疲労攻撃（MFA Fatigue / 承認連打）やAiTMフィッシングに屈する。 |
| **スマートカード (PIV / CAC)** | **○（耐性あり）** | ○ | 高 | PKI基盤が必要。専用カードリーダー・高コストだが強固（官公庁・軍用）。 |
| **FIDO2 / WebAuthn**<br>(ハードウェアキー / パスキー) | **○（耐性あり）** | ○ | 中〜低 | **公開鍵暗号＋Origin Binding**。現在最も推奨される標準規格。 |

---

## 5. CISSP 試験（Domain 5: IAM）における必須論点

1. **NIST SP 800-63B における AAL（Authenticator Assurance Level）の分類:**
   * **AAL3（最高レベルの保証）:** ハードウェアベースの暗号化認証器かつ **Verifier Impersonation Resistance（検証者なりすまし耐性＝フィッシング耐性）** が必須。FIDO2セキュリティキーやPIV/CACが該当。
   * SMSやTOTPは AAL2 までしか満たせない。
2. **共有シークレット（Shared Secret）の排除:**
   * パスワードやOTPシークレットのように「サーバーとクライアント双方が同じ秘密を共有する方式」ではないため、**認証サーバー側のDBがハッキングされてもユーザーの認証秘密（秘密鍵）が漏洩しない**。
3. **生体情報のプライバシー保護:**
   * 指紋や顔認証データ（Biometric Template）は端末内のセキュアエレメント（TPM/Secure Enclave）から一切外に出ない。
   * 生体認証は「端末内部の秘密鍵をアンロックするためのローカル検証（User Verification）」にのみ使用され、サーバーに送信されるのは「秘密鍵で生成された電子署名」のみである。