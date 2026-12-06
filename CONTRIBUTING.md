# 貢獻指南

感謝您有興趣為我們的專案做出貢獻！我們歡迎所有人參與。參與此專案即表示您同意遵守我們的 [行為準則](CODE_OF_CONDUCT.md)。

## 開始使用

1.  **Fork 此儲存庫** 到您的 GitHub 帳號。
2.  **Clone 專案** 到您的電腦。
3.  **安裝相依套件**:
    ```bash
    bun install
    ```


## 開發模式與分支策略

本專案採用 **Rolling 開發模式**。

*   **`rolling`**: 主要開發分支。所有的 Pull Request 都應該以此分支為目標 (base branch)。
*   **`main`**: 穩定分支，用於正式部署。僅由維護者從 `rolling` 合併更新，請勿直接對 `main` 開啟 Pull Request。
*   **`feat/*`**: 用於開發新功能的分支 (例如: `feat/new-login-page`)。
*   **`fix/*`**: 用於修正錯誤的分支 (例如: `fix/login-bug`)。

## 開發流程

1.  從最新的 `rolling` 分支為您的功能或錯誤修正建立新分支：
    ```bash
    git checkout rolling
    git pull
    git checkout -b feat/your-feature-name
    ```
    或
    ```bash
    git checkout -b fix/your-bug-fix
    ```

2.  進行您的修改。

3.  **Linting (程式碼檢查) 與測試**:
    我們使用 `husky` 來確保程式碼品質。在您提交 (commit) 之前，`lint-staged` 會自動執行，僅檢查已 staged 的檔案。

    若要手動檢查整個專案的程式碼風格：
    ```bash
    bun run lint:es:check
    ```
    若要同時自動修正可修正的問題：
    ```bash
    bun run lint:es:fix
    ```

## Commit 訊息規範

我們使用 **Conventional Commits** 讓 commit 訊息保持一致的格式，並透過 `husky` hooks 和 `commitlint` 強制檢查。

**⚠️ 重要：所有的 Commit 訊息必須使用英文撰寫。**

### 格式
每個 commit 訊息包含 **標頭 (header)**、**內文 (body)** 和 **頁尾 (footer)**。標頭有固定格式，包含 **類型 (type)**、**範圍 (scope)** 和 **主旨 (subject)**：

```
<type>(<scope>): <subject>
<空行>
<body>
<空行>
<footer>
```

### 類型 (Type)
必須是以下其中之一：

*   **feat**: 新功能
*   **fix**: 錯誤修正
*   **docs**: 僅修改文件
*   **style**: 不影響程式碼意義的修改（空白、格式、缺少分號等）
*   **refactor**: 既非修正錯誤、也非新增功能的程式碼修改
*   **perf**: 提升效能的程式碼修改
*   **test**: 新增缺少的測試或修正現有測試
*   **build**: 影響建置系統或外部相依套件的修改
*   **ci**: 修改 CI 設定檔與腳本
*   **chore**: 其他不涉及原始碼或測試檔案的修改
*   **revert**: 還原先前的 commit

### 範例
```
feat(auth): add login functionality
```

如果您的 commit 訊息不符合此格式，commit 會被 `husky` 拒絕。

## Pull Request 流程

1.  確認您的程式碼可以成功建置並通過所有檢查。
2.  如果有介面上的變更，請更新 `README.md`。
3.  向 `rolling` 分支提交 Pull Request。
4.  請依照 Pull Request 範本中的檢查清單確認。

## 回報問題

如果您發現錯誤或有任何建議，請先搜尋現有的 Issues。若沒有找到相關問題，歡迎使用提供的範本開啟新 Issue。
