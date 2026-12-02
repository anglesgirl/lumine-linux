# lumine-linux

Lumine Linux 本地 VPN（sing-box TUN）的远程配置文件。

- `config.json`：sing-box 配置（TUN + Cloudflare Gateway DoH + direct + TLS 分片）。
  面板（lumine-linux.py）启动时会从镜像拉取这个文件，规则更新不用重装。
- 镜像地址：https://gh.anglesya.win/anglesgirl/lumine-linux/raw/main/config.json

本地 VPN，不经过任何远程服务器；muse.ai 这类 IP 层被封的目标它救不了。
