Welcome to the dva-antd-mobile-demo wiki!
1. 查看dva脚手架版本
dva -v

2. 采用dva脚手架创建新项目，创建一个名为：dva-antd-mobile-demo的项目
dva new dva-antd-mobile-demo，该命令会自动创建一个名为dva-antd-mobile-demo的项目并完成构建

3. 进入项目文件夹，安装所有依赖。ps：如果使用npm install会出现异常，建议使用yarn进行依赖的安装

4. 在vscode中打开项目文件夹，npm start，项目可以正常启动并浏览。

5. 安装antd-mobile插件
npm install antd-mobile --save

6. 在public/index.html中修改，参考本项目的代码

7. 安装babel-plugin-import插件，按需加载
npm install babel-plugin-import --save-dev
在.webpackrc中增加配置：
"extraBabelPlugins": [
    ["import", { "libraryName": "antd-mobile", "libraryDirectory":"es","style": "css" }]
  ]

8. 新增页面。页面全部放在src/routes文件夹中，demo中新增一个主页，在src/routes下新增一个MainPage文件夹，并在文件夹中新建index.js与index.css文件，分别为页面代码和css文件。
页面中引用自定义css的方式： 
`import styles from './index.css'`
`<div className={styles.subtitle}>主菜单</div>`
注意事项：css文件中样式的名称不能为sub-title这种格式，不能有横杠，应该为：subtitle格式

9. 通过iconfont加入自定义图标。
在项目中选择symbol，下载至本地。解压后，将所有文件拷贝至public/iconfont文件夹下。
在public/index.html中引用。
`<script src="./iconfont/iconfont.js"></script>`
完成配置后，即可像使用antd-mobile自带icon一样使用导入的图标。

10. 增加接口调用demo。增加model和service（未完成）
