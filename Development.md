# 開発者向け文書

JPCOAR Validator の開発環境、検証ルールの更新、テスト、デプロイについて説明します。

## 1. 開発環境とビルド構成

本プロジェクトでは、Ruby、Java、Schematron を使用しています。

検証は、JPCOAR の XML Schema による検証と、追加的な検証ルールから構成されます。追加的な検証ルールについては、2026年10月に、従来の Ruby のプログラムコードによる実装から Schematron へ移行しました。

主なツールと役割は以下のとおりです。

| ツール・ファイル | 役割 |
|---|---|
| Ruby / libxml2 | Web アプリケーション、XML Schema 検証 |
| Schematron | 追加的な検証ルールの記述 |
| SchXslt2 / Saxon-HE | Schematron から XSLT への変換と検証処理 |
| Maven (`pom.xml`) | XSLT 生成、Java 検証サーバのビルド |
| Docker (`Dockerfile`) | Ruby・Java を含む実行環境の構築 |
| Make (`Makefile`) | ローカル開発・テスト用コマンドの統一 |

Java 検証サーバは HTTP API を提供し、Ruby アプリケーションから呼び出します。

## 2. Schematron と生成 XSLT の管理

Schematron の検証ルールは次のファイルで管理します。

```text
schematron/jpcoar2.0.sch
```

SchXslt2 を使用して、以下の XSLT を生成します。

```text
xslt/jpcoar2.0.xsl
```

### 生成方法

ローカル環境で Java 21 と Maven を利用できる場合は、次のコマンドで XSLT を生成します。

```sh
make xslt
```

これは次の Maven コマンドに対応します。

```sh
mvn -B process-resources
```

XSLT の生成処理は `pom.xml` に定義しています。

`mvn package` を実行した場合も、XSLT の生成に加え、Java 検証サーバの実行用 JAR を生成します。

### Git 管理方針

**Schematron (`.sch`) と生成 XSLT (`.xsl`) の両方を Git で管理します。**

- `.sch` を検証ルールの一次ソースとします。
- `.xsl` は生成物とし、原則として直接編集しません。
- `.sch` を変更した際には `make xslt` を実行します。
- `.sch` と `.xsl` の変更は同じコミット・Pull Request に含めます。
- SchXslt2 と Saxon-HE のバージョンは `pom.xml` で管理します。

更新例：

```sh
make xslt
git diff -- xslt/jpcoar2.0.xsl
git add schematron/jpcoar2.0.sch xslt/jpcoar2.0.xsl
git commit -m "Update Schematron validation rules"
```

生成結果がコミット済みの XSLT と一致することは、次のコマンドで確認します。

```sh
make xslt-check
```

このチェックは、未コミットの変更がない状態で実行することを想定しています。

## 3. Makefile の利用方法

主なコマンドは以下のとおりです。

| コマンド | 処理 |
|---|---|
| `make xslt` | Schematron から XSLT を生成・更新 |
| `make xslt-check` | 再生成した XSLT と Git 管理版を比較 |
| `make build` | テスト用 Docker image をビルド |
| `make test` | Docker 内で RSpec を実行 |
| `make build-production` | 本番相当の Docker image をビルド |
| `make run` | 本番相当の Web アプリケーションを起動 |
| `make shell` | Docker コンテナ内でシェルを起動 |
| `make clean` | ローカルの Docker image を削除 |

Makefile は開発者向けのコマンドを提供するものであり、実際の XSLT 生成処理は Maven、実行環境の構築は Docker が担当します。

## 4. テスト

RSpec によるテストを Docker 内で実行します。

```sh
make test
```

Schematron のルールを変更した場合は、XSLT を再生成し、テストを実行します。

```sh
make xslt
make test
```

また、Git 管理された生成 XSLT の更新漏れを防ぐため、CI では `make xslt-check` に相当する確認を行います。

### Ruby 版と Schematron 版の比較

移行期間中は、従来の Ruby による追加検証と Schematron による追加検証の結果を比較します。

特に次の項目を確認します。

- 検出するエラー・警告の種類
- `error_id` と severity の一致
- エラー・警告の発生件数
- メッセージの内容
- 複数の検証条件が該当する場合の挙動

旧実装との差分は、移植ミスによるものか、意図的な仕様改善によるものかを区別して評価します。

## 5. GitHub Actions と Docker イメージ

GitHub Actions では、Docker イメージのビルドと RSpec の実行を行います。

テスト成功後、ビルドしたイメージを GitHub Container Registry（GHCR）へ公開します。

```text
ghcr.io/masao/jpcoar-validator
```

ブランチごとに異なるタグを使用します。

| ブランチ | Docker image tag |
|---|---|
| `main` | `main` |
| `schematron-migration` | `schematron-migration` |

また、特定のコミットに対応する `sha-...` タグも生成します。

Pull Request ではビルドとテストを実行し、GHCR への公開は行いません。

## 6. Render へのデプロイ

本番環境では Render を使用します。

Docker イメージは GitHub Actions 上でビルドし、GHCR に保存します。Render ではビルド済みのイメージを取得して起動することで、Render 側で Maven や Ruby の依存ライブラリをビルドする必要をなくします。

Schematron 移行期間中は、次のように環境を分離します。

| 環境 | 用途 |
|---|---|
| Production | 現行の安定版を公開 |
| Staging | Schematron 移行版の動作確認 |

必要に応じて、GitHub Actions のイメージ公開後に Render の Deploy Hook を呼び出し、再デプロイを行います。

Production への切り替えは、検証結果の比較、統合テスト、本番相当環境での動作確認を終えた後に実施します。

## 7. 開発・リリース方針

新しい機能や検証ルールの修正は、原則として作業ブランチで行い、Pull Request によって取り込みます。

Schematron 移行期間中は `schematron-migration` ブランチで新しい検証方式を開発し、テストと結果比較を十分に実施した後、`main` へ統合します。

実装変更のマージと本番デプロイは別の判断として扱い、必要に応じて段階的に公開します。

検証方式の変更やサーバ構成の変更など、影響範囲の大きい修正は、なるべく独立した Pull Request として管理します。