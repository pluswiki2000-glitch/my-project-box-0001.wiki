JWT（JSON Web Token）は、当事者間で安全に情報をJSONオブジェクトとして転送するためのコンパクトかつURLセーフなオープン標準規格（RFC 7519）です。

トークンはピリオド（`.`）で区切られた **3つのセクション（Header . Payload . Signature）** から構成されます。

```text
[Header (ヘッダー)] . [Payload (ペイロード)] . [Signature (署名)]
```

---

## 1. Header（ヘッダー）

トークンのメタデータ（暗号化・署名アルゴリズム、鍵の識別子）を定義するJSONオブジェクトです（Base64URLエンコードされます）。

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "k-2026-auth-01"
}
```

* **`alg` (Algorithm):** 署名または暗号化に使用する暗号アルゴリズム。
  * 代表例: `RS256`（RSA + SHA-256）、`ES256`（ECDSA + P-256 + SHA-256）、`HS256`（HMAC + SHA-256）。
  * *セキュリティ上の注意点:* かつてライブラリの不備により、`"alg": "none"` による署名検証スキップ攻撃や、共通鍵（HMAC）と公開鍵（RSA）を混同させるアルゴリズム切り替え攻撃（Key Confusion Attack）が頻発しました。そのため、検証側で許可アルゴリズムを明示的に固定（Allowlist）することが必須とされています。
* **`typ` (Type):** トークンの種類。通常は `"JWT"`。明示的なコンテキストを示すために `"at+jwt"`（Access Token）などが使われることもあります。
* **`kid` (Key ID):** 鍵の識別子。IdP（認可サーバー）が鍵のローテーション（Key Rotation）を行う際、検証側（JWKS: JSON Web Key Set）が「どの公開鍵で署名を検証すべきか」を特定するために指定します。

---

## 2. Payload（ペイロード / Claims）

JWTの本体であり、エンティティ（ユーザー等）に関する属性情報や追加メタデータを **Claim（クレーム）** として保持します（Base64URLエンコードされます。暗号化されたJWEでない限り平文としてデコード可能であるため、機微情報・秘密情報の格納は不可）。

RFC 7519 では、以下の3種類のクレームが定義されています。

### ① Registered Claims（登録済みクレーム / 標準予約クレーム）
相互運用のために仕様で事前定義されている標準キーです。

| クレーム | 正式名称 | 意味と役割 | セキュリティ上の検証ポイント |
| :--- | :--- | :--- | :--- |
| **`iss`** | Issuer | トークンの**発行者**（通常はIdPのURL）。 | 受信側が信頼するIdPと完全一致するか検証。 |
| **`sub`** | Subject | トークンの**主体（ユーザーIDやサービスアカウントID）**。 | テナント内やIdP内で一意の識別子。 |
| **`aud`** | Audience | トークンの**想定受信者（対象リソース/API）**。 | **最重要検証項目**。自API宛てでないトークンを拒否する。 |
| **`exp`** | Expiration Time | トークンの**失効日時**（UNIXタイムスタンプ秒）。 | 現在時刻が `exp` を過ぎていれば即座に破棄（401 Unauthorized）。 |
| **`nbf`** | Not Before | トークンが**有効化される日時**（UNIXタイムスタンプ秒）。 | 時計のズレ（Clock Skew）を許容しつつ、指定時刻前は利用不可。 |
| **`iat`** | Issued At | トークンが**発行された日時**（UNIXタイムスタンプ秒）。 | トークンが過度に古いもの（リプレイ攻撃）でないかの判定に利用。 |
| **`jti`** | JWT ID | トークン自体の**一意な識別子（UUIDなど）**。 | トークンの再利用（Replay Attack）防止やブラックリスト管理に使用。 |

### ② Public / Standard Extensions（認可・アクセス制御で広く標準化されたクレーム）
OAuth 2.0 / OIDC などの仕様で拡張・標準利用されているクレームです。

* **`scope` / `scp`:** **認可された操作権限の範囲**（例: `"scope": "read:profile write:orders"`、または配列形式）。クライアントが「どのAPI操作を許可されているか」を示します。
* **`client_id` / `cid`:** トークンを要求したクライアントアプリケーションの識別子。
* **`roles` / `groups`:** ユーザーが所属するロールやグループ（RBACで利用）。
* **OIDC固有のクレーム:** `email`, `email_verified`, `nonce`, `auth_time`, `acr`（認証コンテキストクラス参照 / MFAの有無など）。

### ③ Private Claims（プライベートクレーム / カスタムクレーム）
システムや組織の要件に合わせて独自に定義する項目です。
* 例: `tenant_id`, `department_code`, `organization_id`
* ※BOLA/IDOR対策のように、マルチテナントデータアクセス制御で利用する信頼境界（Trusted Context）をここに格納し、署名で改ざんを防ぎます。

---

## 3. Signature（署名）

トークンの **Integrity（完全性）** と **Authenticity（真正性）** を保証する暗号学的署名です。

### 署名の生成式
Header と Payload を Base64URL エンコードしてピリオドで連結した文字列に対し、指定された秘密鍵（または共通鍵）で署名を生成します。

$$\text{Signature} = \text{Sign}_{Key}\Big(\text{Base64URL}(\text{Header}) \,||\, \text{"."} \,||\, \text{Base64URL}(\text{Payload})\Big)$$

* **検証側の処理:**
  1. トークンの Header から `kid` と `alg` を取得。
  2. IdPの公開鍵（JWKS）を取得・照合。
  3. Header と Payload から算出されるハッシュ値が、Signature の検証結果と一致するか確認。
* **効果:** 攻撃者がPayload内の `sub` や `tenant_id`、`exp` を1文字でも改ざんした場合、署名検証に失敗して即座に拒絶されます。

---

## 4. 「Audience (`aud`)」と「Scope (`scope`)」の比較

API設計やCISSP試験で頻出する、両者の役割分担の整理です。

```text
[Client] ── (JWT) ──> [API Gateway / Resource Server]
                            │
                            ├─ 1. aud の検証: 「このトークンは私宛てのものか？」
                            │                 (Identity / Target Verification)
                            │
                            └─ 2. scope の検証: 「この操作(GET/POST等)を行う権限があるか？」
                                              (Privilege / Authorization Verification)
```

| 項目 | `aud` (Audience) | `scope` (Scope) |
| :--- | :--- | :--- |
| **定義** | **「誰向け（どのサービス向け）のトークンか」** | **「そのサービスで何をしてよいか」** |
| **検証者** | 受信した API サーバー自身 | API サーバー内の各エンドポイント / ハンドラー |
| **具体例** | `https://api.example.com/orders`<br>`payments-service` | `read:orders`<br>`write:orders`<br>`payment:execute` |
| **チェック内容** | 自身の識別子（Resource Identifier）が `aud` に含まれているか。含まれていなければ **`401/403` で門前払い**。 | リクエストされた操作（例: `POST /orders`）に必要なスコープが `scope` に含まれているか。 |
| **防御する脅威** | **Token Substitution（トークン転用攻撃）**<br>悪意あるサービスA向けに正規発行されたトークンを、攻撃者がサービスBに横流しして不正利用するのを防ぐ。 | **Privilege Escalation（権限昇格）**<br>閲覧専用のクライアントが更新・削除APIを叩くのを防ぐ。 |

---

## 5. APIサーバーにおけるJWT検証の実装チェックリスト

リソースサーバー（API側）がJWTを受け取った際、セキュアに処理するための必須検証順序は以下の通りです。

1. **Header の検証:** `alg` が想定通りの安全なアルゴリズム（例: `RS256`）か（`none` を拒否）。
2. **Signature の検証:** 信頼できるIdPの公開鍵（`kid` 対応）で署名が合致するか。
3. **`exp` / `nbf` の検証:** トークンが現在時刻において有効期限内か。
4. **`iss` の検証:** 発行元が自社の正規IdPか。
5. **`aud` の検証:** **自APIを対象としたトークンであるか（他API用トークンの使い回し排除）。**
6. **`scope` / Claims の検証:** 要求された操作権限（Scope）やテナント分離属性（`tenant_id` 等）を満たしているか。