# stargazers-log

我 star 过的仓库清单。按 GitHub 官方 Quickstart 练习建的第一个仓库。

## 怎么记录

每 star 一个仓库，就在下面表格里加一行，格式保持统一：

| 仓库 | 一句话说明 | star 时间 |
|---|---|---|
| [zhangyuannihaoa-glitch/textblob-web-app](https://github.com/zhangyuannihaoa-glitch/textblob-web-app) | TextBlob 全功能演示网页（Streamlit + 百度翻译） | 2026-12-12 |

## 维护命令

```powershell
git add README.md
git commit -m "记录：新增 xxx 仓库"
git push
```

## 备忘

- 这个仓库是练习「仓库 → 分支 → 提交 → 拉取请求」流程用的，可以随便改
- 想看自己 star 过的全部仓库：GitHub 右上角头像 → Your stars
## 练习记录

GitHub Quickstart 的四步流程，逐条打勾：

- [x] 建仓库
- [x] 第一次提交（直接推到 main）
- [x] 建分支 `add-practice-log`
- [x] 在分支上改文件并提交
- [x] 发起拉取请求，合并回 main

这一节本身就是「在分支上改文件」的产物。以后改内容都走这条链：

```powershell
git checkout -b 分支名
# 改文件
git add . && git commit -m "说明"
git push -u origin 分支名
# 网页上开 PR → 合并，然后删掉分支
```

好处是 main 永远是能用的状态，改动先在分支上过一遍，合并前还能看到完整 diff。
