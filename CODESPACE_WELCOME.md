# 🎉 Go Workshop 2025 Codespacesへようこそ！

このファイルは自動生成されています。削除しても問題ありません。

## 📋 環境確認

### 言語・ツール環境
- **Go言語**: go1.21.13
- **GitHub CLI**: 2.78.0

### ワークスペース情報
- **作業ディレクトリ**: /workspaces/wsys25-test0
- **Git設定**:
  - ユーザー名: 未設定
  - メール: 未設定

## 🚀 最初にやること

### 1. 環境確認（Phase 0）
```bash
cd phase0-environment
go run main.go
```

### 2. Goモジュールの個人化 ⚠️重要⚠️
現在のgo.modを個人用に変更してください：

```bash
# 現在のモジュール名を確認
cat go.mod

# 個人用に変更（[USERNAME]と[STUDENT_ID]を実際の値に置き換え）
go mod edit -module github.com/[USERNAME]/go-workshop-2025-[STUDENT_ID]
go mod tidy
```

**例**:
```bash
# 学籍番号AXY29123の田中太郎さんの場合
go mod edit -module github.com/tanaka-taro-AXY29123/go-workshop-2025-s2025001
go mod tidy
```

### 3. Git設定（初回のみ）
```bash
git config --global user.name "あなたの名前"
git config --global user.email "your.email@example.com"
```

## 💡 便利なコマンド

### 基本操作
- `make help`: 利用可能なコマンド一覧
- `make test`: 全テストの実行
- `make format`: コードフォーマット
- `make check`: 静的解析

### Phase別実行
- `make run-phase0`: Phase 0の実行
- `make run-hello`: Hello Worldの実行

### トラブルシューティング
- `make verify`: 環境・設定の確認
- `make clean`: 生成ファイルの削除
- `make deps`: 依存関係の更新

## 🆘 困ったときは

1. **GitHubでIssueを作成**：
   - 「🆘 質問・ヘルプ要請」テンプレートを使用
   - 具体的な問題内容を記載

2. **よくある問題**：
   - go.modのモジュール名が正しく変更されているか確認
   - `go mod tidy`を実行したか確認
   - Codespacesを再起動してみる

## 📚 学習の進め方

1. **Phase 0**: 環境確認
2. **Phase 1**: Go言語基礎
3. **Phase 2**: Web開発応用

各Phaseの詳細は、対応するディレクトリのREADME.mdをご確認ください。

---

**頑張って学習しましょう！** 🚀
プログラミングの世界へようこそ！
