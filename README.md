# 考研择校网页部署包

把本文件夹里的全部内容上传到 GitHub 仓库根目录，然后在仓库设置里开启 GitHub Pages。

建议路径结构保持如下：

```text
index.html
schools-data.js
majors-data.js
scores/
subjects/shards/*.json.gz
.nojekyll
```

注意事项：

- 不需要上传外层目录里的爬虫脚本、日志文件、`subjects-data.js`、`subjects-data.json`。
- 初试科目数据已合并并 gzip 压缩为 30 个分片文件，避免 GitHub 网页端一次上传超过 100 个文件或单文件过大。
- 上传包里的 `majors-data.js` 已做网页部署瘦身，只保留筛选需要的字段。
- GitHub Pages 的入口文件就是 `index.html`。
