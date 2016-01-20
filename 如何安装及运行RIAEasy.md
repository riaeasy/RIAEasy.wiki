1. RIAEasy 1.0 自带服务端，运行在 java 8 环境下。
1. 下载 zip 包，解压；或者 Fork 到本机。运行 包目录里的 run.bat 即可启动服务。
1. 默认通过 nginx 提供对外 http 服务，端口是 8081.
1. 业务服务由嵌入的 JettyServer 提供，端口是 8088，由 nginx 转发对外提供服务
1. 启动后，浏览器可以通过 http://localhost:8081 进行访问6、nginx 配置为包目录里的 conf/nginx.conf，应用配置为包目录的 config.js 和 jssrc/app-riaeasy/serverApp/serverApp.js