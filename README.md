> [!IMPORTANT]
> このリポジトリは [samples-dotnet](https://github.com/kiyo7447/samples-dotnet/tree/main/rabbitmq-redis) に統合しました。今後の更新は統合先で行います。

# クラウドネイティブアプリのサンプル（RabbitMQ / Redis）

RabbitMQとRedisを.NETから使うコンソールアプリのサンプルです。

## 構成

- `RabbitMQConsoleApp/`: メッセージの送受信。引数 `s` で送信、`r` で受信
- `RedisConsoleApp/`: Redisを使った分散キャッシュ。接続先は `localhost:6379`

## 環境

- .NET 5
- RabbitMQとRedis（それぞれ起動しておく必要があります）

## 実行例

```sh
dotnet run --project RabbitMQConsoleApp -- r
dotnet run --project RabbitMQConsoleApp -- s
```
