### ファイル命名規則＋実装規則

#### Components (*.tsx)
-	大文字始まりのパスカルケース（PascalCase）を使用。
-	命名は 目的+要素タイプ の形式。\
  例: UserSelect.tsx, LoginButton.tsx
- 要素タイプの省略はなし。例えば、doBtn.tsxではなく、doButton.tsxとする。
- 異なるコンポーネントを保持するコンポーネントは、`${目的}+${主の要素タイプ}+With+${副の要素タイプ}`とする。
  例: RadioWithLabel.tsx
- 複数コンポーネントを組み合わせたコンポーネントは、`${目的}+[Block|Container]`とする。
  - スコープ範囲の大きいものは Container > Block となります。
    ```jsx
    <Container>
      <Block>
        <Component1 />
        <Component2 />
      </Block>
    </Container>
    ```

#### Hooks (use*.ts)
- use で始めるキャメルケース（camelCase）形式。\
  例: useAuth.ts, useFetchUser.ts
- 1ファイル1Hooks
- returnの型はObjectとする。

#### Constants (*.ts)
- キャメルケースで記述。定数の内容に基づいた命名。\
  例: apiRoutes.ts, formDefaults.ts

#### Utils / Helpers / Lib (*.ts)
- 原則として、ファイル名は名詞または名詞句（目的・カテゴリ名）とする。

命名例:
```
utils/
├── numberUtils.ts           # 数値関連
├── arrayUtils.ts            # 配列関連
├── dateUtils.ts             # 日付関連
├── validationUtils.ts       # バリデーション関連
├── stringUtils.ts           # 文字列汎用関数
├── numberUtils.ts           # 数値関連
├── objectUtils.ts           # オブジェクト関連
```
```
lib/
├── apiClient.ts       # 外部 API 呼び出し
├── auth.ts            # 認証関連処理
├── firebase.ts        # Firebase 初期化
```
```
helpers/
├── chart.ts        # チャート関連
├── aiChat.ts       # AIチャット関連
├── hooks.ts        # フック関連
├── state.ts        # 状態管理関連
```

⸻

### 変数命名規則
-	キャメルケース（camelCase） を基本とする。
-	定数は UPPER_SNAKE_CASE。
-	配列や関数名には意味のある接尾/接頭語を使う。\
  例: userList, isLoading, handleSubmit, fetchData
-	boolean 型には is, has, can を接頭語とする。\
  例: isOpen, hasPermission, canSubmit

⸻

### 型定義（TypeScript）
- 型は types/ に分離し、ファイル拡張子は *.d.ts を推奨。
  

#### 型名の命名規則
- パスカルケース（PascalCase） を使用する
- Props 型：<Component名>Props\
  例: LoginFormProps, UserCardProps
- API レスポンス / リクエスト型：
  - レスポンス → <Resource>Response
  - リクエスト → <Action><Resource>Request\
    例: FetchUserResponse, CreateUserRequest

⸻