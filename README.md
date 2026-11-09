# MyBlog

## 项目介绍
个人搭建的blog项目

## 主要软件介绍
1. Vue3
2. Django5.2


## 安装教程
* 强烈建议按照对应系统版本开始部署，并下载对应版本软件，未尝试跨平台部署，可能存在兼容性问题
### 开发环境安装（Windows10 x64）
* 点击链接安装[node.js20.19.4](https://nodejs.org/dist/v20.19.4/node-v20.19.4-x64.msi)
* 点击链接安装[Python3.12.9](https://www.python.org/ftp/python/3.12.9/python-3.12.9-amd64.exe)
* 点击链接安装[Mysql-community-8.0.43.0](https://dev.mysql.com/get/Downloads/MySQLInstaller/mysql-installer-community-8.0.43.0.msi)
* 安装后端依赖
```bash
cd my-blog/back/depend_manage
pip install -r requirements.txt
```
* 登录数据库
```bash
mysql -u root -p
```
* 创建项目数据库
```sql
CREATE DATABASE `webproject` CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_general_ci';
```
* 数据库权限管理配置（创建专门管理web数据库的用户，避免直接使用root用户）
1. 创建允许本地登录的用户（localhost）
```sql
CREATE USER 'admin'@'localhost' IDENTIFIED BY '密码';
```
2. 创建允许远程登录的用户（%表示所有IP，也可指定具体IP如'192.168.1.%'）
```sql
CREATE USER 'admin'@'%' IDENTIFIED BY '密码';
```
3. 授予对webproject数据库的所有权限（本地用户）
```sql
GRANT ALL PRIVILEGES ON webproject.* TO 'admin'@'localhost';
GRANT PROCESS ON *.* TO 'admin'@'localhost';
```
4. 授予对webproject数据库的所有权限（远程用户）
```sql
GRANT ALL PRIVILEGES ON webproject.* TO 'admin'@'%';
GRANT PROCESS ON *.* TO 'admin'@'%';
```
5. 刷新权限使配置生效
```sql
FLUSH PRIVILEGES;
quit;
```
* 导入数据库结构
```bash
cd my-blog/back/depend_manage
mysql -u admin -p webproject < ./webproject.sql
```
* 初始化首个用户（创建第一个管理员用户，同时也是作者用户）
```bash
# 注意：
# 1. 密码需符合规则：至少8位，包含数字、大写字母、小写字母
# 2. 密保答案只能包含中文、英文和数字
# 3. 用户名不能使用数据库保留字（如SELECT、INSERT等）
cd my-blog/back/depend_manage
python init_admin_user.py <用户名> <密码> <密保问题> <密保答案>
```
* 修改webproject\back\blog_back\set_dev.py
  * 将['PASSWORD': '密码',]改为自己配置的数据库密码
* 安装前端依赖
```bash
cd my-blog/front/blog_front  #找到项目根目录并进入前端目录
npm install
```

### 服务器部署（腾讯云服务器OpenCloudOS9）
* 创建项目文件夹并clone仓库源代码
```bash
mkdir /webproject
cd /webproject
git clone https://gitee.com/REDlyb/my-blog.git
```
* 安装开发工具组
```bash
dnf groupinstall "Development Tools" -y
```
* 安装相关依赖
```bash
dnf install zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel libffi-devel xz-devel -y
```
* 创建下载文件夹并下载Python3.12.9
```bash
mkdir /downloads
cd /downloads
wget https://www.python.org/ftp/python/3.12.9/Python-3.12.9.tgz
```
* 解压Python源码
```bash
tar zxvf Python-3.12.9.tgz
cd Python-3.12.9/
```
* 编译安装
```bash
./configure --prefix=/usr/local/python3.12 --enable-optimizations --with-ensurepip=install
make && make altinstall
```
* 创建软链接
```bash
echo 'export PATH=/usr/local/python3.12/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```
* 将pip3.12链接为pip
```bash
ln -s /usr/local/python3.12/bin/pip3.12 /usr/bin/pip
```
* 配置数据库
```bash
dnf update -y
dnf install mariadb-server -y
systemctl start mariadb
systemctl enable mariadb
```
* 设置数据库安全配置
```bash
mysql_secure_installation
```
1. #验证当前root密码
2. N  #不启用 unix_socket 认证
3. Y  #修改数据库root用户密码
4. 输入和确认新密码
5. Y  #删除匿名用户
6. Y  #禁止root远程登录
7. Y  #删除测试数据库
8. Y  #重新加载数据库

* 登录数据库
```bash
mysql -u root -p
```
* 创建项目数据库
```sql
CREATE DATABASE `webproject` CHARACTER SET 'utf8mb4' COLLATE 'utf8mb4_general_ci';
```
* 数据库权限管理配置（创建专门管理web数据库的用户，避免直接使用root用户）
1. 创建允许本地登录的用户（localhost）
```sql
CREATE USER 'admin'@'localhost' IDENTIFIED BY '密码';
```
2. 创建允许远程登录的用户（%表示所有IP，也可指定具体IP如'192.168.1.%'）
```sql
CREATE USER 'admin'@'%' IDENTIFIED BY '密码';
```
3. 授予对webproject数据库的所有权限（本地用户）
```sql
GRANT ALL PRIVILEGES ON webproject.* TO 'admin'@'localhost';
```
4. 授予对webproject数据库的所有权限（远程用户）
```sql
GRANT ALL PRIVILEGES ON webproject.* TO 'admin'@'%';
```
5. 刷新权限使配置生效
```sql
FLUSH PRIVILEGES;
quit;
```
* 导入数据库字段
```bash
mysql -u admin -p webproject < /webproject/my-blog/back/depend_manage/webproject.sql
```
* 初始化管理员用户（创建第一个管理员用户，同时也是作者用户）
```bash
# 注意：
# 1. 密码需符合规则：至少8位，包含数字、大写字母、小写字母
# 2. 密保答案只能包含中文、英文和数字
# 3. 用户名不能使用数据库保留字（如SELECT、INSERT等）
cd /webproject/my-blog/back/depend_manage
python3.12 init_admin_user.py <用户名> <密码> <密保问题> <密保答案>
```
* 安装数据库开发工具组和要所用到的依赖
```bash
dnf install mariadb-devel -y
```
* 安装依赖
```bash
pip install -r /webproject/my-blog/back/depend_manage/requirements.txt
```
* 配置环境变量
1. 生成 Secret Key：
```bash
# 一定要复制或记录输出值，后续需要填入.env文件
python3.12 -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```
2. 在 `/webproject/my-blog/back/blog_back/` 目录下创建 `.env` 文件：
```bash
vim /webproject/my-blog/back/blog_back/.env
```
3. 填入生产环境配置：
```bash
# Django Secret Key（填入上述Secret Key值）
DJANGO_SECRET_KEY=

# 数据库连接配置（必须根据实际值进行配置）
DB_NAME=webproject
DB_USER=admin
DB_PASSWORD=密码
DB_HOST=127.0.0.1  # 或数据库服务器的实际IP
```
4. 修改后端环境引用：
```bash
vim /webproject/my-blog/back/blog_back/settings.py
```
将 `CURRENT_ENV = 'dev'` 改为 `CURRENT_ENV = 'prod'`
* 安装uwsgi容器
```bash
pip install uwsgi
```
* 运行uwsgi
```bash
uwsgi --ini /webproject/my-blog/back/depend_manage/uwsgi.ini
```
* 安装nginx
```bash
dnf install nginx
vim /etc/nginx/nginx.conf
```
找到server所处位置，并在其中做修改

有域名可以在server_name后添加

修改：
```nginx
root         /usr/share/nginx/html/dist;
```
添加：
```nginx
client_max_body_size 300M; #上传文件大小限制，可按实际需求进行修改。

location / { 

        try_files $uri $uri/ /index.html;

}

location /api/ {
        proxy_pass http://127.0.0.1:8000; #如果前后端不在同一台服务器，则需要修改为对应服务器的ip
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
}

# 网盘直链：wget/curl 访问 /network_disk/用户ID/文件名 时直接下文件，而不是返回前端 HTML
# 目录路径（无扩展名，如 /network_disk/4）仍走 SPA
location ~ "^/network_disk/.+\.[A-Za-z0-9]{1,10}$" {
        rewrite ^/network_disk/(.*)$ /api/network_disk/download/$1 break;
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;
}

# 爱情小窝地图：前端请求 /geo/areas_v3/bound/*.json，转到阿里云 DataV
# 必须和上面的 location 写在同一个提供网站的 server 里（开启 HTTPS 时写在 443 的 server）
# Host 要改成阿里云域名；Referer 置空，否则阿里云会按来源站拒绝（403 denied by Referer ACL）
# proxy_pass 末尾的 / 会去掉 /geo 前缀
location /geo/ {
        proxy_pass https://geo.datav.aliyun.com/;
        proxy_set_header Host geo.datav.aliyun.com;
        proxy_set_header Referer "";
        proxy_ssl_server_name on;
        proxy_ssl_name geo.datav.aliyun.com;
}
```
本地开发由 `front/blog_front/vite.config.js` 做同样的 `/geo` 转发，不用改 Nginx。台湾没有市级边界，浏览器里 `710000_full.json` 返回 404 是正常现象，页面会改请求 `710000.json`。
* 安装nodejs
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
\. "$HOME/.nvm/nvm.sh"
nvm install 20
```
* 安装项目依赖
```bash
cd /webproject/my-blog/front/blog_front
npm install
```
* 构建项目
```bash
npm run build
```
* 拷贝打包后的文件到nginx目录下
```bash
cp -r /webproject/my-blog/front/blog_front/dist/ /usr/share/nginx/html/
```
* 启动nginx
```bash
systemctl start nginx
```
* 执行上述步骤后即可完成部署，可通过访问服务器IP或域名进行访问。

## 拓展功能（非必须组件，步骤过程中可能出现的问题不再详细描述解决方案，仅做快速搭建最小步骤。）

### 网盘容量自动管理脚本配置
* 编辑 crontab：
```bash
crontab -e
```
* 添加以下行（每天0:00执行）：
```bash
0 0 * * * cd /webproject/my-blog/back && /usr/local/python3.12/bin/python3.12 manage.py cleanup_old_files >/dev/null 2>&1
```
* `--days [(int)天数]`: 指定删除多少天前修改的文件（不带该参数则默认7天）
* `--dry-run`: 预览模式，仅显示将要删除的文件，不实际删除
* `--no-log`: 不写入日志文件，仅输出到控制台（默认情况下会同时输出到控制台和日志文件）

### 同频影院

* 编译 MediaMTX：`back/cinema/scripts/deploy_mediamtx.sh`（源码在 `back/cinema/mediamtx/`，嵌入资源在 `mediamtx_embed/`；需 Go 1.26+）。`go build` 会下载 WebRTC/RTSP 等第三方库；国内可 `export GOPROXY=https://goproxy.cn,direct`。若希望服务器不联网编译：在有网机器执行 `./deploy_mediamtx.sh vendor`，把 `back/cinema/mediamtx/vendor/` 拷到服务器同路径后再编译。
* 应用配置在 `config_back.json` 的 `mediamtx` 节点：`ffmpeg_bin`
* MediaMTX 写在 `back/cinema/mediamtx/cinema.yml`；流路径固定为 `cinema`，RTSP/API/信令固定 `127.0.0.1`。管理后台可改 ffmpeg、日志级别和公网 ICE 地址
* 开播流程：管理后台先点「转码」，将片源预处理为 **1920×1080@30**（片头加 **10 秒黑屏**，文件写在 `api/static/cinema/ready/`）。完成后再点「启动推流」。推流只播转码文件：视频 `-c:v copy`，音频转 `libopus`。未转码不能播放。删除影片时会同时删除原片和转码文件。管理页可选择开播时间点（默认片头），用于中断后续播。
* 转码固定 **单线程 + nice 10**，避免把 2 核打满影响网站。
* FFmpeg 需同时支持 **`libx264`（转码）** 和 **`libopus`（推流）**（见下文 OpenCloudOS 说明）
* 推流与放映相关日志均写入 `log/back.log`（`[cinema]` / `[ffmpeg]` / mediamtx 进程输出），由现有后端日志轮转管理
* 观众页通过 WebRTC(WHEP) 观看

#### FFmpeg（OpenCloudOS / RHEL 系）

OpenCloudOS 等发行版自带的 `dnf install ffmpeg` **通常不含 `libx264`**（仅有 `libopenh264` 等，且实测常无法用于推流）。需单独安装 GPL 版 FFmpeg，并在管理后台或 `config_back.json` 中设置 `ffmpeg_bin` 指向该二进制。

```bash
# 1. 下载带 libx264 的 FFmpeg（BtbN GPL 构建）
cd /opt
curl -L -o ffmpeg-gpl.tar.xz \
  'https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-linux64-gpl.tar.xz'
tar xf ffmpeg-gpl.tar.xz
# 解压目录名随构建变化。用 ls 确认真实路径，常见为：
# /opt/ffmpeg-master-latest-linux64-gpl/bin/ffmpeg

# 2. 确认二进制存在且 libx264 可用（路径以 ls 为准，不要照抄）
ls /opt/ffmpeg-master-latest-linux64-gpl/bin/ffmpeg
/opt/ffmpeg-master-latest-linux64-gpl/bin/ffmpeg -encoders 2>/dev/null | grep libx264

# 3. 在 config_back.json 的 mediamtx.ffmpeg_bin 或管理后台填写上一步的真实路径，例如：
#    /opt/ffmpeg-master-latest-linux64-gpl/bin/ffmpeg
```

若启动推流报「没有那个文件或目录」，说明填写的 `ffmpeg_bin` 在磁盘上不存在（解压目录可能不是文档里的示例路径）。请用 `ls` 确认 `bin/ffmpeg` 后改配置并重启 uWSGI。

若仍报 `Unknown encoder 'libx264'`，说明 uWSGI 实际用到的仍是系统 `/usr/bin/ffmpeg`，请改配置后重启 uWSGI。

```bash
# 安装 Go 1.26+ 后编译 mediamtx
# 国内镜像（可选）：export GOPROXY=https://goproxy.cn,direct
cd /webproject/my-blog/back/cinema/scripts
# 有网机器可先：./deploy_mediamtx.sh vendor
./deploy_mediamtx.sh
```

公网 WebRTC：博客与 MediaMTX 同机时，在管理页填写 `webrtcAdditionalHosts`（这台服务器的公网 IP 或域名），防火墙放行 **UDP 8189**。RTSP（8554）和控制 API（9997）保持 `127.0.0.1`，不要对公网开放。

## 参与贡献
1. 李远博