# APIM v2 AI Gateway バッファー制限の検証

Azure API Management (APIM) v2 の AI Gateway 利用時に、ペイロードサイズとポリシーの組み合わせが動作へ与える影響を検証するリポジトリです。Bicep で検証環境を構成し、Python でリクエストの生成・送信と結果の記録を行う予定です。

## 検証したいこと

出発点は、APIM v2 の Buffered payload size の 2 MiB 制限が、`llm-*` ポリシー利用時にどのように影響するか、という疑問です。**各ポリシーが本文を全量バッファリングするかは未確認であり、検証前に結論としません。**

- 本文を加工しない中継を基準に、各ポリシーを個別に有効化して比較する。
- リクエスト側とレスポンス側のサイズを独立に変える。
- 通常の JSON 応答と SSE のストリーミング応答を比較する。
- `llm-token-limit`、`llm-content-safety`、`llm-semantic-cache-lookup`／`llm-semantic-cache-store` を対象候補とする。
- バッファー上限とキャッシュ可能な応答サイズ上限を区別し、キャッシュは初回取得と再取得の両方を確認する。

2 MiB は 2,097,152 bytes として扱い、境界直下・境界値・境界直上と、小さい正常系を比較します。文字数やトークン数ではなく、JSON シリアライズ後の UTF-8 本文の実バイト数を記録します。Base64 を含む場合もエンコード後のサイズを対象にします。

## 構成方針

以下は今後コードを追加するときの配置方針です。検証コードや Azure リソースはまだ作成していません。

| 配置先 | 役割 |
| --- | --- |
| `infra/` | APIM と必要な検証用リソースを定義する Bicep |
| `policies/` | ケースごとの APIM ポリシー XML |
| `scripts/` | Python によるペイロード生成、検証実行、結果の集計 |
| `results/` | 実行条件、観測データ、検証結果 |

サイズを制御できるモックバックエンドでゲートウェイの挙動を切り分け、実サービスが必要なポリシーは別ケースで確認します。モックだけの観測を、実モデルや外部サービスとの連携結果として扱いません。

## 作業を始める前に

想定するツールは Azure CLI、Bicep CLI、Python 3 です。導入状況は次のコマンドで確認できます。

```powershell
az version
az bicep version
python --version
```

検証環境を実装する前に、対象サブスクリプション、リージョン、APIM の v2 SKU、必要な外部サービスと費用を決めます。デプロイや有料 API 呼び出しは、対象と費用の確認後に実施します。実際のビルド・実行コマンドと Python 依存関係は、コード追加時にこの README へ追記します。

## 結果の保存

実行ごとに `results/<YYYYMMDDTHHMMSSZ>-<case-id>/` を作成し、条件と観測結果をまとめます。時刻は UTC とし、実行間の結果を上書きしません。記録項目は [results/README.md](results/README.md) を参照してください。

合成データを使用し、API キー、アクセストークン、接続文字列、実際の顧客プロンプトを保存しないでください。ヘッダー、本文、トレースにも秘密情報が含まれ得るため、保存前に除去します。

## 参考資料

仕様の確認時には参照日と対象 SKU を記録し、公式の記述・仮説・実測を分けます。

- [APIM ゲートウェイのランタイム制限](https://learn.microsoft.com/azure/api-management/api-management-gateways-overview#gateway-runtime-limits)
- [forward-request](https://learn.microsoft.com/azure/api-management/forward-request-policy)
- [Server-Sent Events と APIM](https://learn.microsoft.com/azure/api-management/how-to-server-sent-events)
- [llm-token-limit](https://learn.microsoft.com/azure/api-management/llm-token-limit-policy)
- [llm-content-safety](https://learn.microsoft.com/azure/api-management/llm-content-safety-policy)
- [llm-semantic-cache-lookup](https://learn.microsoft.com/azure/api-management/llm-semantic-cache-lookup-policy)
- [llm-semantic-cache-store](https://learn.microsoft.com/azure/api-management/llm-semantic-cache-store-policy)
