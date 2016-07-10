部署最简单的nodejs项目，利用expressjs框架

选择：
- 国外用heroku
- 国内用leancloud

用leancloud的步骤
- 克隆我们实现准备好的项目[503-expressjs-hosted](https://github.com/qianxueseng-com/js-projects)
```
git clone git@github.com:qianxueseng-com/js-projects.git
cd js-projects/503-expressjs-hosted
npm install
npm install -g avoscloud-code --registry=https://registry.npm.taobao.org #安装leancloud的命令行工具
```

- 去leancloud上创建一个应用
- 关联应用。这里的 appId 填上你在 LeanCloud 上创建的某一应用的 appId 即可。503-expressjs 则有点像 Git 里的 remote 名称。
```
lean app add 503-expressjs <appId>
```

- 启动项目本地测试，访问http://localhost:3000
```
lean up
```

- 部署到远程
```
lean deploy
```

- 指定域名 qxs.leanapp.cn
```
云引擎 -> 设置 -> Web 主机域名 -> 保存
```

- 访问域名 qxs.leanapp.cn

- 做点小的改用，再次部署`lean deploy`，并再次访问



