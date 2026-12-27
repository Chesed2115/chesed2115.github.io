# chesed2115.github.io

Chesed 的个人主页，GitHub Pages 托管，自定义域名 <https://home.chesed1793.top/>。

## 文件

| 文件 | 用途 |
| --- | --- |
| `index.html` | 主页：简介、联系方式、底部「記錄」文章列表 |
| `admin.html` | 管理页：验证 GitHub 令牌后发佈 / 修改 / 删除记录 |
| `data/posts.json` | 所有文章，按发佈时间倒序存放 |
| `CNAME` | 自定义域名 `home.chesed1793.top` |
| `.nojekyll` | 让 GitHub Pages 按纯静态文件部署 |

页面全部是手写 HTML/CSS/JS，没有框架、构建步骤或第三方 CDN 依赖。

## 写一篇记录

1. 打开管理页 <https://home.chesed1793.top/admin.html>（主页页脚右下角也有一个不显眼的「管理」链接）。
2. 第一次在这台装置的浏览器上，需要贴上 GitHub 令牌（见下一节）。
3. 在「寫一段話」里输入内容，按「發佈」。内容只有纯文字，会保留换行。
4. 在下面「已發佈」列表里可以「編輯」或「刪除」旧文章，操作前会弹出自绘的确认框。
5. GitHub Pages 收到新的提交后会自动重新部署，通常 1–2 分钟生效；主页每次载入都会抓最新的 `data/posts.json`。刷新主页如果还是旧的，稍等片刻再试。

## GitHub 令牌怎么创建

管理页是纯静态页面，没有自己的服务器，所以用 GitHub 的细粒度个人访问令牌（fine-grained personal access token）来确认「只有主人能写」：

1. 用主頁主人的 GitHub 账号（`Chesed2115`）打开 <https://github.com/settings/personal-access-tokens/new>。
2. **Token name**：随便填，例如 `homepage-blog`。
3. **Expiration**：选你喜欢的期限（到期后重新生成一个贴进来即可）。
4. **Repository access**：选 `Only select repositories`，只勾 `chesed2115.github.io`。
5. **Permissions → Repository permissions → Contents**：设为 `Read and write`（其余保持默认）。
6. 点 `Generate token`，复制生成的那串 `github_pat_…`，回到管理页贴进去，点「登入」。

说明：

- 令牌只保存在你当前浏览器的 `localStorage`（键名 `chesed-homepage-admin-token`），不会写进仓库、源码或任何服务器。
- 换装置、换浏览器或清除站点数据后，需要重新贴一次。
- 令牌遗失或怀疑外泄时，在 GitHub 的令牌页面撤销它，再生成新的。
- 管理页登录时会向 GitHub 确认三件事：令牌有效、账号是 `Chesed2115`、对这个仓库有 push 权限。没有有效令牌的人只能看到登录框，不能发佈、修改或删除。
- 不要把这个令牌写进任何文件或截图里。

## 数据结构

`data/posts.json`：

```json
{
  "version": 1,
  "posts": [
    {
      "id": "唯一标识",
      "content": "纯文字内容，换行原样保留",
      "createdAt": "2026-12-27T11:30:00.000Z",
      "updatedAt": "2026-12-27T11:30:00.000Z"
    }
  ]
}
```

- 前台按 `createdAt` 从新到旧显示，每条显示日期和时间（固定按 Asia/Taipei 时区）。
- 正文只用 `textContent` 渲染，HTML 一律转义，不会被执行。
- 修改文章只改 `content` 与 `updatedAt`，发佈时间 `createdAt` 不变，所以排序位置不变。
