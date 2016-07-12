## 部署一个React counter

## 要点
- 把jsx转换为javascript
- 把React连到DOM上
- 部署到服务器上

## 安装React和React-dom
```
npm install react react-dom --save 
```

## JSX转换为javascript
- 利用babel
```
npm install babel-cli --save-dev 
npm install babel-plugin-transform-react-jsx --save-dev
 ./node_modules/.bin/babel --plugins transform-react-jsx public/js/main.js  > public/js/bundle.js
```

## 把这个命令设置为一个可以快速运行的快捷键，在package.json中写成这样
```
  "scripts": {
    "start": "node server.js",
    "build": "./node_modules/.bin/babel --plugins transform-react-jsx public/js/main.js  > public/js/bundle.js"
  },
```

## 需要修改我们的index.html，把main.js改成bundle.js
```
    <script src="js/bundle.js"></script>
```