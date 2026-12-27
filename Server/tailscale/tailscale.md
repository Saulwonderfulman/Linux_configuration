# 安装
curl -fsSL https://tailscale.com/install.sh | sh
# 启动并登陆
sudo tailscale up

电脑直接打开连接登陆即可，不用隧道。记下ip地址
# 关闭密钥过期
Tailscale 网页控制台 → Machines，找到你的服务器 → 点右侧 ··· → Disable key expiry
