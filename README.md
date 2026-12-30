# learn-github

GitHub 入门练习仓库。目标是跑通一遍完整的「克隆 → 修改 → 提交 → 推送 → 分支 → PR」流程。

## 0. 准备

本机已通过 `gh auth login` 授权，用户名 `lwr492189993-max`。确认状态：

```bash
gh auth status
```

## 1. 把仓库拉到本地

```bash
gh repo clone lwr492189993-max/learn-github
cd learn-github
```

`git clone` 也可以，只是 `gh` 会自动配好 remote 和认证。

## 2. 日常改代码四步

```bash
git status                 # 看哪些文件改了
git add .                  # 暂存全部改动（也可只加某个文件）
git commit -m "说明改了什么" # 生成一个提交记录
git push                   # 推到 GitHub 远端
```

提交信息写「做了什么」，别写 `update`、`fix` 这种没信息量的词。

## 3. 拉回别人的改动

```bash
git pull
```

多人协作时，先 `git pull` 再改，能少很多冲突。

## 4. 分支与 Pull Request（PR）

不要直接在 `main` 上改，开分支更安全：

```bash
git switch -c feature/my-change   # 建并切到新分支
# 改文件 → git add → git commit
git push -u origin feature/my-change
gh pr create --fill                # 在网页上发起 PR
gh pr merge                        # 合并后删除分支
```

合并前 GitHub 会做 diff 审查，这就是团队协作的核心机制。

## 5. 常用 gh 命令

| 命令 | 作用 |
| --- | --- |
| `gh repo list` | 列出我的仓库 |
| `gh repo create NAME --public --add-readme` | 新建仓库并带 README |
| `gh repo view` | 在浏览器打开当前仓库 |
| `gh issue create` | 新建 Issue（提需求/报 bug） |
| `gh pr create` | 新建 Pull Request |
| `gh pr list` | 查看 PR 列表 |

## 6. 动手练一次

1. 修改 `hello.py` 里的名字。
2. 跑 `python3 hello.py` 看输出。
3. 执行 `git status` → `git add .` → `git commit -m "..."`，观察 `git status` 的变化。
4. 执行 `git push`，刷新 https://github.com/lwr492189993-max/learn-github 看网页同步。
5. 用 `git switch -c` 开个分支改点东西，再走一次 `gh pr create --fill` 并合并。

## 7. 三个容易踩的坑

- **先 pull 再 push**：远端有别人提交时直接 push 会被拒绝。
- **别提交密钥**：`.gitignore` 已排除常见敏感文件，但 `.env` 之类要自己确认没被 `git add`。
- **改错了想撤回**：未提交用 `git restore 文件名`；已提交未推送用 `git reset --soft HEAD~1`。
