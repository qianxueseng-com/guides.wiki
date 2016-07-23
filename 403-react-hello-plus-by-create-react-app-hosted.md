# 部署一个react hello，用Facebook官方的生成器

# 课前要求
- 安装node 4.*版本，一定要是4.0以上
```
node -v
```
- 安装最新的npm版本
```
npm -v
```
- 安装leancloud的命令行工具
```
npm install -g leancloud-cli
```

# 要点
- 意识到开发环境和生产环境的区别
- 用Facebook官方生成器生成应用(配置都是开发环境的)
- 部署到服务器上(配置都是生产环境的)

# 安装工具并用工具来生成代码
```
npm install -g create-react-app
create-react-app 403-react-hello-plus
```

# 修改下
```
npm run start
```

# 生成production的文件
```
npm run build
```

# 然后部署到leancloud


# Refs
- https://facebook.github.io/react/blog/2016/07/22/create-apps-with-no-configuration.html
