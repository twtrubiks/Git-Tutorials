# git-filter-repo 使用指南

[English Version](git_filter_repo_tutorial_en.md)

Git 官方推薦的歷史重寫工具，用於清理敏感資料、縮減 repo 大小等任務。

> 官方 Repo: https://github.com/newren/git-filter-repo

以下內容已使用 git-filter-repo 最新版本搭配 git 2.47 實際測試過。

---

## 為什麼需要 git-filter-repo

### 常見使用情境

| 情境           | 說明                                  |
| -------------- | ------------------------------------- |
| 移除敏感資料   | 密碼、API Key、Token 不小心 commit 了 |
| 縮減 repo 大小 | 移除歷史中的大檔案 (影片、zip 等)     |
| 提取子目錄     | 將 monorepo 的一部分獨立成新 repo     |
| 批次修改       | 替換所有歷史中的文字、修改作者資訊    |

### 為什麼不用 git filter-branch

Git 官方已不推薦使用 `git filter-branch` (官方文件直接建議改用 `git filter-repo`)，原因：

- **效能差**：filter-branch 在大型 repo 上非常慢，filter-repo 快上好幾個數量級
- **容易出錯**：filter-branch 有許多陷阱，容易不小心弄壞歷史
- **功能有限**：filter-repo 提供更多進階功能

---

## 安裝

### 系統需求

- Git >= 2.36.0
- Python >= 3.6

### 安裝方式

```bash
# pip 安裝
pip install git-filter-repo

# macOS
brew install git-filter-repo

# Ubuntu/Debian
apt install git-filter-repo

# 驗證安裝
git filter-repo --version
```

它其實只是一個單一的 Python 檔案，也可以直接從官方 repo 下載 `git-filter-repo` 放到 `PATH` 裡面。

---

## 核心原理

### 重寫歷史的連鎖反應

commit ID 是由 commit 的內容 (檔案、父 commit ID、作者、訊息等) 計算出來的，

當任何內容改變時，commit ID 就會改變。由於每個 commit 都指向父 commit，這會產生**連鎖反應**：

```
原始歷史:  A → B → C → D → E
               ↑
          (這裡有敏感資料)

執行 filter-repo 後:

1. A 沒有任何改變 → hash 維持不變
2. 重建 B' (替換敏感資料 → tree 改變 → hash 改變)
3. 重建 C' (parent 從 B 變成 B' → hash 改變)
4. 重建 D' (parent 從 C 變成 C' → hash 改變)
5. 重建 E' (parent 從 D 變成 D' → hash 改變)

新歷史:  A → B' → C' → D' → E'
```

即使 C、D、E 的內容沒變，因為父 commit ID 變了，它們的 hash 也會改變。

也就是說，**從第一個被修改的 commit 開始，之後所有的 commit ID 都會改變**，

在它之前的 commit (例如上面的 A) 則不受影響。

### 底層運作機制

```
git fast-export → 過濾 stream → git fast-import
```

git-filter-repo 使用 Git 的 fast-export/import 機制，直接操作底層資料格式，因此效能極佳。

---

## 常用指令

### 1. 移除特定檔案

從所有歷史中移除檔案：

```bash
git filter-repo --path <檔案路徑> --invert-paths
```

範例：

```bash
# 移除 .env 檔案
git filter-repo --path .env --invert-paths

# 移除整個目錄
git filter-repo --path secrets/ --invert-paths

# 移除多個檔案
git filter-repo --path .env --path credentials.json --invert-paths
```

### 2. 替換敏感文字

將歷史中的特定文字替換為其他內容：

```bash
# 建立替換規則檔案
echo 'old_password==>REDACTED' > replacements.txt
echo 'api_key_123==>API_KEY_PLACEHOLDER' >> replacements.txt

# 執行替換
git filter-repo --replace-text replacements.txt
```

替換規則格式：

```
原始文字==>替換文字
regex:正則表達式==>替換文字
glob:萬用字元樣式==>替換文字
```

注意：

- `glob:` 和 `regex:` 比對的都是**檔案內容裡的文字**，不是檔名

  (例如 `glob:*.txt==>X` 會把內容中出現的 `notes.txt` 這段文字換成 `X`，而不是去處理 `.txt` 檔案)

- 如果省略 `==>替換文字`，預設會被替換成 `***REMOVED***`

- `--replace-text` 只處理檔案內容，如果要替換 commit 訊息請使用 `--replace-message`

### 3. 只保留特定目錄

```bash
# 只保留 src/ 目錄，其他全部移除 (路徑仍然是 src/xxx)
git filter-repo --path src/

# 保留多個目錄
git filter-repo --path src/ --path docs/
```

注意 `--path src/` 只是把其他東西移除，檔案的路徑不會變，還是 `src/app.py`。

如果想要把子目錄**提取成為 repo 的根目錄** (`src/app.py` 變成 `app.py`)，要使用：

```bash
git filter-repo --subdirectory-filter src
```

### 4. 移動目錄到子目錄

把整個 repo 的內容都搬到一個子目錄底下 (`app.py` 變成 `<新目錄名>/app.py`)：

```bash
git filter-repo --to-subdirectory-filter <新目錄名>
```

### 5. 修改作者資訊

```bash
# 建立 mailmap 檔案
echo 'New Name <new@email.com> Old Name <old@email.com>' > mailmap

# 執行修改
git filter-repo --mailmap mailmap
```

author 和 committer 都會一起被修改。

### 6. 移除大檔案

```bash
# 移除超過 10MB 的檔案
git filter-repo --strip-blobs-bigger-than 10M
```

---

## 實際案例

### 案例：從歷史中移除 JWT Token

情境：不小心將 JWT Token 寫入設定檔並 commit 了

**第一件事永遠是先去把這個 Token 作廢 (revoke) 並換新的**，

因為只要曾經 push 出去，就應該假設已經外洩，改寫歷史只是善後。

```bash
# 步驟 0: 重新 clone 一份乾淨的 repo 來操作 (建議)
git clone <repo-url> clean-repo
cd clean-repo

# 步驟 1: 確認敏感資料存在
git log --all -p -S "eyJhbGciOiJIUzI1NiIs" --oneline

# 步驟 2: 方法 A - 移除整個檔案
git filter-repo --path config/settings.json --invert-paths

# 步驟 2: 方法 B - 只替換敏感內容
echo 'eyJhbGciOiJIUzI1NiIs...完整token...==>REDACTED_TOKEN' > ../replacements.txt
git filter-repo --replace-text ../replacements.txt

# 步驟 3: 驗證已移除
git log --all -p -S "eyJhbGciOiJIUzI1NiIs" --oneline
# 應該沒有輸出

# 步驟 4: 把 remote 加回來 (filter-repo 會自動移除 origin)
git remote add origin <repo-url>

# 步驟 5: 強制推送到遠端
git push origin --force --all
git push origin --force --tags
```

(`replacements.txt` 請放在 repo 外面，避免不小心又把它 commit 進去)

### 案例：縮減 repo 大小

```bash
# 找出大檔案
git rev-list --objects --all | \
  git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' | \
  awk '/^blob/ {print $3, $4}' | \
  sort -rn | head -20

# 或是使用 filter-repo 內建的分析功能 (不會修改任何東西)
# 報告會產生在 .git/filter-repo/analysis/ 底下
git filter-repo --analyze

# 移除超過 50MB 的檔案
git filter-repo --strip-blobs-bigger-than 50M
```

filter-repo 執行完會自動清除 reflog 並執行 `git gc --prune=now`，

所以 `.git` 會馬上變小，不需要再自己手動執行 `git gc`。

(單純執行 `git gc` 沒辦法清掉還存在歷史裡面的大檔案，可參考 [git gc](README.md#git-gc))

---

## 注意事項

### 1. 備份優先，並在全新的 clone 上操作

filter-repo 的操作是不可逆的，執行前務必備份：

```bash
# 建立完整備份
git clone --mirror <repo> backup.git
```

官方建議的做法是**重新 clone 一份，在這份全新的 clone 上執行**，

原本的 repo 就是你的備份。

### 2. 什麼時候需要 --force 參數

filter-repo 預設只願意在「全新的 clone」上執行，

如果它發現這個 repo 不像是剛 clone 下來的 (例如有 reflog 紀錄、有未 push 的修改)，就會中止：

```text
Aborting: Refusing to destructively overwrite repo history since
this does not look like a fresh clone.
Please operate on a fresh clone instead.  If you want to proceed
anyway, use --force.
```

這時候有兩個選擇：

- 重新 clone 一份再執行 (建議)
- 確定有備份之後，加上 `--force` 強制執行

```bash
git filter-repo --path secret.txt --invert-paths --force
```

補充：在同一個 repo 連續執行第二次、第三次 filter-repo 時，**不需要**加 `--force`，

因為它會用 `.git/filter-repo/already_ran` 這個檔案記住已經執行過了，

所以不要去刪除 `.git/filter-repo` 資料夾 (刪掉之後反而會被要求加上 `--force`)。

### 3. origin 會被自動移除

執行完 filter-repo 之後，`origin` 這個 remote 會被**自動移除**，

這是刻意設計的安全機制，避免你不小心把新舊歷史混在一起。

所以要推送之前，需要先把 remote 加回來，再強制推送：

```bash
git remote add origin <repo-url>

git push origin --force --all
git push origin --force --tags
```

### 4. 團隊協作注意

歷史被改寫之後，其他人手上的舊 repo 都還是舊的歷史。

建議大家**直接重新 clone**：

```bash
git clone <repo>
```

如果一定要沿用舊的資料夾，可以強制同步 (本地未 push 的 commit 會不見)：

```bash
git fetch origin
git reset --hard origin/main
```

千萬不要用 `git pull`，它會把舊的歷史和新的歷史 merge 在一起，

再 push 上去的話，被清掉的東西就全部回來了，而且 commit 還會變成兩份。

### 5. 重寫後的影響

| 項目             | 是否改變                                               |
| ---------------- | ------------------------------------------------------ |
| Commit ID (hash) | 從第一個被修改的 commit 開始，之後全部都會改變         |
| Commit 時間      | 保持不變                                               |
| Commit 訊息      | 保持不變 (但訊息中提到的舊 commit hash 會自動換成新的) |
| 作者資訊         | 保持不變 (除非使用 mailmap)                            |
| 空的 commit      | 因為過濾而變成空的 commit 會被自動移除                 |

### 6. 敏感資料的額外提醒

- 密碼、Token 一旦 push 過，請**先作廢並更換**，不要只依賴改寫歷史

- 就算強制推送了，GitHub 這類平台上舊的 commit 仍可能透過 PR、fork、快取被看到，

  必要時需要聯絡平台客服協助清除

- 官方針對這個情境提供了 `--sensitive-data-removal` 參數以及完整的處理流程，可參考官方手冊

---

## 參考資源

- [官方 GitHub Repo](https://github.com/newren/git-filter-repo)
- [官方使用手冊](https://htmlpreview.github.io/?https://github.com/newren/git-filter-repo/blob/docs/html/git-filter-repo.html)
- [Git 官方推薦說明](https://git-scm.com/docs/git-filter-branch#_warning)
