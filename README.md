# 每日复盘 · GitHub Pages（pagevault 加密）

公开静态站点，部署在 `wenwenzju.github.io/<仓库名>/`。
首页 `index.html` 是公开索引（只有日期），每篇复盘在 `reports/` 下用 pagevault `--wrap` 整页加密，访客输密码才能看。

> 安全口径：这是**客户端加密**，密文全网可下载，防的是随手点开和搜索引擎抓取，防不住拿到文件后离线爆破。敏感内容（持仓、贷款金额等）不要放进来。强密码是唯一屏障。

## 目录结构

```
review_site/
├── index.html          # 公开首页，日期索引
├── reports/
│   └── YYYY-MM-DD.html # 加密后的复盘页
└── .gitignore          # 忽略密码文件
```

密码存在仓库外：`C:\Users\wenwa\WorkBuddy\Claw\workbuddy_ws\pagevault_password.txt`（20 位随机强密码）。**别把密码或 `.pagevault.yaml` 提交进仓库。**

## 新增一篇复盘

工具：`C:\Users\wenwa\anaconda3\envs\bigqmt\Scripts\pagevault.exe`

先把当天的自包含复盘 HTML（图片 base64 内嵌）复制成 `YYYY-MM-DD.html` 放到临时目录，然后：

```bash
PW=$(cat "C:\Users\wenwa\WorkBuddy\Claw\workbuddy_ws\pagevault_password.txt")
PV="C:\Users\wenwa\anaconda3\envs\bigqmt\Scripts\pagevault.exe"
PAGEVAULT_PASSWORD="$PW" "$PV" lock "<源 html>" --wrap -d "C:\Users\wenwa\WorkBuddy\Claw\review_site\reports"
```

再在 `index.html` 的 `<ul>` 里加一条 `<li>`（照 2026-12-02 的格式），然后：

```bash
cd "C:\Users\wenwa\WorkBuddy\Claw\review_site"
git add . && git commit -m "add review YYYY-MM-DD" && git push
```

push 后 1~2 分钟 GitHub Pages 自动更新。

## 更换密码

改密码后需要对**所有**历史复盘重新加密（旧密文用旧密码，不会自动失效，但访问者手里的旧密码仍能打开旧文件）：

```bash
# 1. 更新 pagevault_password.txt
# 2. 用新密码重新 lock 每一篇（源 html 需在 _pvsrc 保留）
# 3. git add/commit/push
```

## 校验

```bash
PW=$(cat "...\pagevault_password.txt")
"$PV" inspect "reports/2026-12-02.html" --check -p "$PW"   # Password: correct
grep -c "每日复盘" "reports/2026-12-02.html"              # 应为 0，无明文泄漏
```
