#  解决github登录问题(自动更新)

## 修改host文件方式

​		这里仅仅提供修改hosts文件方式，解决DNS污染问题，但由于是国外服务器，时延一般仍然在200左右。



​		这个问题目前无法解决，有条件的uu可以挂梯子。

**将hosts文件从文件夹中拉出，否则没有修改权限。**

目录为C:\WINDOWS\system32\drivers\etc

<img src="C:\Users\Sakura\AppData\Roaming\Typora\typora-user-images\image-20221215182129007.png" alt="image-20221215182129007" style="zoom:50%;" />

将文件进行替换。

**将下面的DNS列表粘贴至文件最后一行**

可以在这里获得最新的DNS列表https://github.com/521xueweihan/GitHub520（自动更新）

也可以直接复制以下列表，（2022年12月15日）

140.82.112.25                 alive.github.com
140.82.112.5                  api.github.com
185.199.110.153               assets-cdn.github.com
185.199.108.133               avatars.githubusercontent.com
185.199.108.133               avatars0.githubusercontent.com
185.199.108.133               avatars1.githubusercontent.com
185.199.108.133               avatars2.githubusercontent.com
185.199.108.133               avatars3.githubusercontent.com
185.199.108.133               avatars4.githubusercontent.com
185.199.108.133               avatars5.githubusercontent.com
185.199.108.133               camo.githubusercontent.com
140.82.112.21                 central.github.com
185.199.108.133               cloud.githubusercontent.com
140.82.114.9                  codeload.github.com
140.82.114.22                 collector.github.com
185.199.108.133               desktop.githubusercontent.com
185.199.108.133               favicons.githubusercontent.com
140.82.113.4                  gist.github.com
52.217.48.36                  github-cloud.s3.amazonaws.com
52.216.82.216                 github-com.s3.amazonaws.com
52.216.186.75                 github-production-release-asset-2e65be.s3.amazonaws.com
54.231.172.137                github-production-repository-file-5c1aeb.s3.amazonaws.com
52.216.8.171                  github-production-user-asset-6210df.s3.amazonaws.com
192.0.66.2                    github.blog
140.82.112.4                  github.com
140.82.114.17                 github.community
185.199.109.154               github.githubassets.com
151.101.65.194                github.global.ssl.fastly.net
185.199.110.153               github.io
185.199.108.133               github.map.fastly.net
185.199.110.153               githubstatus.com
140.82.113.26                 live.github.com
185.199.108.133               media.githubusercontent.com
185.199.108.133               objects.githubusercontent.com
13.107.43.16                  pipelines.actions.githubusercontent.com
185.199.108.133               raw.githubusercontent.com
185.199.108.133               user-images.githubusercontent.com
13.107.227.40                 vscode.dev