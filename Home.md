Welcome to the my-docker-drawio wiki!

#### 魔改 (2023/1/11)

目的：

- 開個 container 其內容在 /usr/local/tomcat 位置執行 draw sever 。
- draw 路徑在 /usr/local/tomcat/webapps/draw 。
- 用 docker -v "$(pwd)"/my-drawio:/usr/local/tomcat/webapps/draw 參數，對照開發環境程式與 container draw 網站內容路徑。

使用 [DOCKERFILE `/main/Dockerfile`](https://github.com/YauHsien/my-docker-drawio/blob/dev/main/Dockerfile)。

癥結：

- 用指令 `docker run -it --rm --name="draw" -p 8080:8080 -p 8443:8443 -v "$(pwd)"/my-drawio:/usr/local/tomcat/webapps/draw my-docker-drawio`
  - 將發現網站內容變成 404 ；因原本放置在 image 內的網站內容，被 `-v "$(pwd)"/my-drawio:/usr/local/tomcat/webapps/draw` 替換為空目錄，假定路徑 `"$(pwd)"/my-drawio` 為空目錄。

處理：

- 接著癥結處指令，依 [DOCKERFILE L12](https://github.com/YauHsien/my-docker-drawio/blob/dev/main/Dockerfile#L12) 與 [DOCKERFILE L37](https://github.com/YauHsien/my-docker-drawio/blob/dev/main/Dockerfile#L37) 手續，在本機環境將 [DOCKERFILE](https://github.com/YauHsien/my-docker-drawio/blob/dev/main/Dockerfile) 編譯為 draw.war 並解壓縮並將內容放置到 `"$(pwd)"/my-drawio/` 內。
- 說穿了，魔改版的 image 內可不放置 `/usr/local/tomcat/webapps/draw/` 路徑之下的網站內容，而只須開設路徑。將欲開發的網站內容以 docker volume 參數填入該位置。
- 結論：發行版的 image 是「網站內容」 + 「App server tomcat」，則開發版 image 為「App server tomcat」 + 「將開發內容用 docker volume 參數填進去」。