一、文件与目录操作
ls -lh # 查看文件详情（大小人性化显示）
ls -la # 显示隐藏文件
cd /path # 切换目录
pwd # 显示当前路径
mkdir -p a/b/c # 递归创建目录
cp -r src dst # 递归复制
mv old new # 移动/重命名
rm -rf dir # 强制递归删除（慎用）
touch file.txt # 创建空文件

二、文件查看与编辑
cat file # 查看全部内容
less file # 分页查看（q 退出）
head -n 20 file # 前 20 行
tail -n 20 file # 后 20 行
tail -f log # 实时跟踪日志
vim file # 编辑文件（i 插入，:wq 保存退出）
nano file # 简单编辑器

三、查找与搜索
find /path -name "*.log" # 按名字查找
find /path -type f -size +100M # 查找大文件
grep -rn "keyword" /path # 递归搜索内容
grep -i "word" file # 忽略大小写
which python # 查找命令位置
locate file # 快速查找（需 updatedb）

四、权限与用户
chmod 755 file # 修改权限
chmod +x script.sh # 添加执行权限
chown user:group file # 修改所有者
sudo command # 以 root 执行
whoami # 当前用户
passwd # 修改密码

五、进程与系统
ps aux # 查看所有进程
top / htop # 实时监控
kill -9 PID # 强制结束进程
killall nginx # 按名字结束
df -h # 磁盘使用
du -sh dir # 目录大小
free -h # 内存使用
uptime # 系统负载
uname -a # 系统信息

六、网络
ping host # 连通性测试
curl -I url # 查看 HTTP 头
wget url # 下载文件
netstat -tulnp # 查看端口（或 ss -tulnp）
ip addr # 查看 IP
ssh user@host # 远程登录
scp file user@host:/p # 远程复制

七、压缩与打包
tar -czvf a.tar.gz dir/ # 打包压缩
tar -xzvf a.tar.gz # 解压
zip -r a.zip dir/ # zip 压缩
unzip a.zip # 解压 zip

八、管道与重定向
command > file # 覆盖输出
command >> file # 追加输出
command 2>&1 # 错误合并到标准输出
ps aux | grep nginx # 管道过滤
wc -l file # 统计行数
sort file | uniq # 排序去重

九、软件包管理
Debian/Ubuntu
apt update && apt upgrade
apt install package
apt remove package

CentOS/RHEL
yum install package
dnf install package

十、实用技巧
history # 命令历史
!! # 重复上一条命令
Ctrl+R # 搜索历史命令
alias ll='ls -alh' # 设置别名
man command # 查看手册
command --help # 快速帮助
