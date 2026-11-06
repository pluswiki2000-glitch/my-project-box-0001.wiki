# CISSP ドメイン3 集中リファレンス

---

## 1. 全体像と概念の整理 (Mental Map)

CISSP試験（Domain 3: Security Architecture and Engineering）において、プラットフォームの整合性保護は「信頼の起点（Root of Trust）」からOS・アプリケーションに至るまでの「信頼の連鎖（Chain of Trust）」として問われます。

| 概念 / 技術 | 主なセキュリティ目標 (CIA) | 制御の種別 | 核心機能 |
| :--- | :--- | :--- | :--- |
| **Hardware Root of Trust (RoT)** | 完全性 (Integrity) / 機密性 (Confidentiality) | 予防的 (Preventive) | 改ざん不能なハードウェアを起点とした信頼境界の確立 |
| **UEFI Secure Boot** | 完全性 (Integrity) | 予防的 (Preventive) | 未署名・改ざんされたブートローダー/カーネルの**実行阻止** |
| **Measured Boot** | 完全性 (Integrity) / 否認防止 (Non-repudiation) | 検知・監査 (Detective) | 実行される各コンポーネントのハッシュ値をTPMへ**測定・記録** |
| **TPM & PCR** | 機密性 (Confidentiality) / 完全性 (Integrity) | 予防的 & 検知 | 状態の暗号学的記録（Extend）および鍵の封印（Sealing） |
| **Remote Attestation** | 完全性 (Integrity) / 認証 (Authentication) | 検知・認可 (Detective / Directive) | 外部検証者に対してシステムの健全性を**暗号学的に証明** |

---

## 2. 各要素の詳細解説

### 2.1 Hardware Root of Trust (RoT)
* **概要**:
  * セキュリティ検証の起点となる、無条件に信頼されるハードウェアコンポーネント。
  * ソフトウェア的に改ざんできないROM（Read-Only Memory）や専用セキュリティチップ（TPM、Apple Secure Enclave、Google Titan、Intel ME/AMD PSP等）に組み込まれる。
* **CISSPでのポイント**:
  * ソフトウェアはソフトウェア自身の完全性を証明できない（自己言及のパラドックス）。そのため、**物理ハードウェア層にアンカー（錨）を下ろす**必要がある。
  * **RTM (Root of Trust for Measurement)**: システム状態を測定する起点（CRTM: Core RTM）。
  * **RTS (Root of Trust for Storage)**: 暗号鍵や機密データを安全に保管・カプセル化する機能。
  * **RTR (Root of Trust for Reporting)**: 測定結果を署名して外部へ正確に報告する機能。

---

### 2.2 UEFI Secure Boot
* **概要**:
  * PC起動時に、ファームウェアからOSカーネルに至るバイナリのデジタル署名を検証し、信頼されたコードのみを実行する仕組み。
* **主な特徴**:
  * **署名検証**: マザーボードのNVRAM内に格納された公開鍵データベース（`db`、`KEK`、`PK`）と失効リスト（`dbx`）を使用。
  * **実行のゲートキーパー**: 署名が不正または未登録の場合、起動処理をその場で停止（Execution Halt）。
* **防御対象**:
  * **Bootkit / Rootkit**: OSロード前に常駐する低層マルウェア。
  * 改ざんされたブートマネージャーや不正なUSBブートメディア。
* **CISSPでの識別ポイント**:
  * Secure Bootは**「止める（Prevent）」**技術であり、**「記録・報告する（Detect/Report）」**機能は持たない。

---

### 2.3 TPM (Trusted Platform Module)
* **概要**:
  * 暗号処理、安全な鍵生成・保管、およびプラットフォーム測定値の保持をハードウェアレベルで提供する耐タンパー性（Tamper-resistant）チップ（ISO/IEC 11889準拠）。
* **主要機能**:
  * **乱数生成 (TRNG)**: ハードウェアベースのエントロピーソース。
  * **非対称/対称鍵生成と保護**: 秘密鍵をチップ外に出さず、暗号化/署名演算をチップ内部で実行。
  * **プラットフォーム整合性の保持**: PCR（Platform Configuration Register）の管理。
* **暗号鍵の階層**:
  * **EK (Endorsement Key)**: 製造時に埋め込まれるチップ固有の不変キー（TPMの身元証明）。
  * **SRK (Storage Root Key)**: TPM内部に作成されるストレージ階層の親鍵。
  * **AK / AIK (Attestation Key / Attestation Identity Key)**: リモート構成証明でPCR署名に用いる鍵（プライバシー保護のためEKから派生）。

---

### 2.4 PCR (Platform Configuration Register)
* **概要**:
  * TPM内部にある特殊なレジスタ。測定値（コードや設定のハッシュ値）を保持する。
* **動作メカニズム: Extend (拡張)**:
  * PCRは任意値による**上書き（Write）が物理的に不可能**。
  * 常に過去のPCR値と新たな入力ハッシュ値を結合（Concatenate）して再ハッシュする暗号学的拡張（Extend）のみを受け付ける。
    $$PCR_{new} = \text{Hash}(PCR_{old} \parallel \text{Data Hash})$$
  * これにより、**「何が実行されたか」**だけでなく**「どの順番で実行されたか」**が不可逆的に刻まれる。
* **CISSPでの利用例**:
  * **Sealing (封印)**: ドライブ暗号化（BitLocker等）の復号鍵をTPMに保管する際、「特定のPCR値（例: PCR 7のSecure Boot状態など）が期待値と完全一致する場合のみ鍵をUnseal（解放）する」ポリシーを設定。改ざんされた環境ではOS起動・復号を阻止する。

---

### 2.5 Measured Boot (測定ブート)
* **概要**:
  * 電源投入からOSカーネル、ドライバの読み込みに至る各ステップで、実行直前のコードと設定パラメータのハッシュ値を計算し、TPMのPCRへ順次Extendしていくプロセス。
* **特徴**:
  * **実行をブロックしない**: Secure Bootとは対照的に、コードの署名可否に関わらず「測定してログに書き込み、そのまま実行」を継続する。
  * **TCG Event Log**: 測定された内容の詳細履歴（どのバイナリが測定されたか）をOS側のログに保持。PCRのダイジェスト値と突き合わせることで証跡の完全性を保証する。
* **CISSPでの識別ポイント**:
  * 「実行を阻止する（Secure Boot）」と「状態を客観的に記録する（Measured Boot）」の違い。

---

### 2.6 Remote Attestation (リモート構成証明)
* **概要**:
  * クライアントが自らの起動状態（PCR値および測定ログ）を、ネットワーク上の信頼された検証サーバー（Relying Party / Attestation Server）へ送信し、プラットフォームの整合性を第三者証明するメカニズム。
* **プロセスの流れ**:
  1. **Nonceの受信**: 再送攻撃（Replay Attack）を防ぐため、検証サーバーがクライアントへランダム値（Nonce）を提示。
  2. **TPM Quote（署名）**: TPM内部で現在のPCR値群とNonceを結合し、AK（Attestation Key）でデジタル署名を施す。
  3. **送信と検証**: クライアントは署名済みデータ（Quote）とTCG Event Logをサーバーへ送る。
  4. **評価・認可**: サーバー側で署名を検証し、Event LogからPCR期待値を再計算して一致を確認。
* **主な用途とゼロトラスト（Zero Trust Architecture）**:
  * **ネットワークアクセスコントロール (NAC)**: 健全性が証明されたエンドポイントのみに社内リソースやVPN接続を許可。
  * **条件付きアクセス (Conditional Access)**: 不正パッチやマルウェアに感染したデバイスからのSaaSアクセス遮断。

---

## 3. CISSP試験で問われる重要対比マトリクス

### 対比 1: Secure Boot vs. Measured Boot

| 項目 | UEFI Secure Boot | Measured Boot |
| :--- | :--- | :--- |
| **主目的** | 悪意あるコードの**実行阻止 (Prevention)** | 実行されたコードの**証跡記録 (Detection / Audit)** |
| **判定場所** | ローカル（ファームウェア内） | リモート検証サーバーまたはローカルTPMポリシー |
| **未認証コード検出時** | 起動を即座に中断 | 測定値をPCRにExtendして起動を続行 |
| **暗号依存先** | 公開鍵証明書 (`db`, `KEK`, `PK`) | ハッシュ関数（SHA-256等）とTPM PCR |

### 対比 2: Binding vs. Sealing (TPM機能の識別)

* **Binding**: TPMの公開鍵を用いてデータを暗号化すること。特定のTPMチップでのみ復号可能になるが、プラットフォームの構成状態（PCR）は問わない。
* **Sealing**: データの暗号化に加えて**「特定のPCR状態」を条件にバインド**すること。構成が1ビットでも改ざんされると、同じハードウェアであってもUnseal（復号）できない。

---

## 4. ドメイン3 試験対策のチェックリスト (Quick Review)

- [ ] **Root of Trust** はハードウェアレベルで定義され、Chain of Trustの根底となる。
- [ ] **Secure Boot** はデジタル署名を用いてルートキットのブートプロセス侵入を防ぐ。
- [ ] **Measured Boot** は署名の有無にかかわらず各ステージをハッシュ化し、TPMのPCRに記録する。
- [ ] **PCRのExtend動作**は可換性がなく ($A+B \neq B+A$)、起動順序の変更も検知できる。
- [ ] **Sealing** は「正しいプラットフォーム整合性（PCR値）」が存在する場合にのみ暗号鍵をアンロックする。
- [ ] **Remote Attestation** はゼロトラストにおいて「デバイスの完全性を第三者的に検証する」不可欠な技術である。
- [ ] **AK / AIK** はプライバシー保護のためにEKの代わりとしてRemote Attestationの署名に用いられる。