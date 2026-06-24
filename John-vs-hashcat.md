| 比較項目 | John the Ripper | Hashcat |
| --- | --- | --- |
| **Acceleration** (ハードウェア加速) | 主に CPU を使用 | 主に GPU を使用（CPUへのフォールバックも可能） |
| **Speed (MD5/SHA)** (解析速度) | 高速 | 極めて高速 |
| **Format detection** (ハッシュ形式の識別) | 自動識別が優秀 | 明示的なモード指定が必要 |
| **Non-standard formats** (非標準形式への対応) | 非常に優れている | 良好 |
| **Rule sets** (ルール・辞書) | 組み込みルール ＋ 拡張可能 | 膨大なファイルライブラリ |
| **Best for** (最適な用途) | 迅速な試行、多様なフォーマット、Linuxの shadow ファイルの解析など | 長時間の本格的な攻撃、GPU を活用した高速なクラッキング |