# READ FIRST：Final Project 繳交說明

本 repo 以 **git submodule** 收錄各組的 final project。每組的程式碼放在自己的 GitHub repo，再透過 **Pull Request（PR）** 把連結加進來。

## 1. 建立組別的 repo

1. 組內選定**一位**組員，用該組員的 GitHub 帳號建立 final project 的 repo。
2. Repo 請設為 **Public**，否則其他人無法 clone submodule。
3. 其他組員可從 `Settings → Collaborators` 加入，共同開發。

## 2. 有使用 free5GC 的程式碼：移除 submodule link

free5GC 本身就用 submodule 管理各個 NF。為了避免 submodule 層數太多，請先移除這些 link，讓程式碼直接成為你們 repo 的一般檔案。**沒有使用 free5GC 的組別可跳過這一步。**

> ⚠️ 以下指令會刪除各 NF 自己的 git 紀錄。如果已經在 NF 裡改過程式碼，請先備份。

```bash
# 務必加上 --recursive，否則 NF 資料夾會是空的
git clone --recursive https://github.com/free5gc/free5gc.git
cd free5gc

# 移除 submodule link（檔案會保留）
git config -f .gitmodules --get-regexp '\.path$' | awk '{print $2}' | xargs git rm --cached
git rm -f .gitmodules

# 刪除各 submodule 內殘留的 git 資訊
find . -mindepth 2 \( -name .git -o -name .gitmodules \) -prune -exec rm -rf {} +
rm -rf .git/modules

# 以一般檔案重新加入並 commit
# 需要 -f，否則 webconsole 有些必要檔案會被 .gitignore 略過；請在編譯前執行
git add -f .
git commit -m "chore: remove submodule links"

# 改為推送到自己組的 repo
git remote set-url origin https://github.com/<帳號>/<你們的 repo>.git
git push -u origin HEAD:main
```

確認是否移除乾淨，以下指令應該**沒有任何輸出**：

```bash
git ls-files -s | grep ^160000
```

也請到 GitHub 上確認 `NFs/` 底下的資料夾可以點開，並看得到程式碼。

## 3. 把 project 加進本 repo

先將本 repo **fork** 到自己的帳號，再執行（以第 1 組為例，資料夾名稱為 `group01`）：

```bash
git clone https://github.com/<帳號>/115-final-project.git
cd 115-final-project
git checkout -b group01

# submodule 請使用 HTTPS 網址，不要用 SSH（git@github.com:...）
git submodule add https://github.com/<帳號>/<你們的 repo>.git group01
```

接著編輯本 repo 的 `README.md`，在檔案最後加上你們的組別、主題與 description：

```markdown
## （組別編號：主題）

description：簡單說明 project 的動機、做了什麼，以及成果。
```

例如：

```markdown
## （第 1 組：free5GC 流量監控系統）

本專題在 free5GC 上實作流量監控功能，收集 UPF 的流量資訊，並以網頁即時呈現。
```

## 4. 發 PR

```bash
git add README.md .gitmodules group01
git commit -m "Add group01 final project"
git push -u origin group01
```

到 GitHub 對 `cndi-free5gc/115-final-project` 的 `main` 發 PR，標題請寫 `（組別編號：主題）`。

PR 應該只包含以下三項變更，請不要動到其他組的內容：

- `README.md`：你們組的段落
- `.gitmodules`：你們組的 submodule
- `groupXX`：你們組的 submodule link

如果 PR 顯示 conflict，通常是因為其他組先 merge 了。請同步最新的 `main`，解 conflict 時**保留所有組別的內容**。

## 5. PR merge 之後還想更新程式碼

Submodule 只會指向某一個固定的 commit，所以 push 到自己的 repo 後，本 repo **不會自動更新**。請先同步 fork 的 `main`，開新的 branch，再發一次 PR：

```bash
git submodule update --init group01
git submodule update --remote group01
git add group01
git commit -m "Update group01 final project"
```

## 繳交前檢查

- [ ] 組別的 repo 是 Public
- [ ] 有使用 free5GC 的話，已移除 submodule link
- [ ] `README.md` 已加上 `## （組別編號：主題）` 與 description
- [ ] Submodule 使用 HTTPS 網址，並指向最新的 commit
- [ ] 已對本 repo 的 `main` 發 PR
