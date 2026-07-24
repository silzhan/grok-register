# Grok-Register 部署总结

部署时间：2026-07-23
环境：Windows 11 → WSL 2 (Debian 13) → FlClash 代理

## 已装组件
- Go 1.26.5、Python 3.13 + CloakBrowser、Docker 26.1.5
- grok CLI 注册机主程序

## 日常用法
```
wsl -d Debian                              # 进入 WSL
dockerd --iptables=false --bridge=none &   # 启动 Docker（如果没跑）
grok start -t 10 --thread 2               # 注册
grok status / grok logs -f                # 查看状态
grok stop                                  # 停止

# 跑完后释放内存（停掉 Docker 容器）
cd /mnt/c/Users/tuotuo/Desktop/grok-register/clearance && docker-compose down
docker rm -f grok-proxy 2>/dev/null
```

## 验证结果
- TLS 指纹 chrome_131 → x.ai 直连成功
- Turnstile 验证码 mint 成功
- 试跑注册 1 个：SSO=1 OAuth=1 fail=0

## 产出目录
/root/.grok/outputs/<run_id>/CPA/*.json
/root/.grok/outputs/<run_id>/SSO/accounts.txt
/root/.grok/outputs/<run_id>/grok2api/tokens.txt

详细文档见桌面 grok-register/DEPLOYMENT_SUMMARY.md