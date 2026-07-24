# Grok-Register 部署总结

> 部署时间：2026-07-23
> 部署环境：Windows 11 → WSL 2 (Debian 13 Trixie)

---

## 目录结构

```
C:\Users\tuotuo\Desktop\grok-register/    ← 源码（Windows 侧）
/opt/cloakbrowser-venv/                   ← Python venv（WSL 侧）
/root/.grok/                              ← 数据目录（WSL 侧）
├── config.env                            ← 配置文件
├── logs/                                 ← 运行日志
└── outputs/                              ← 注册产出
```

---

## 已安装组件

| 组件 | 版本 | 用途 |
|------|------|------|
| Go | 1.26.5 | 编译 CLI |
| Python | 3.13.5 | Turnstile 验证码 |
| CloakBrowser | 0.5.1 | 无头浏览器（过 CF） |
| Docker | 26.1.5 | 清障栈（WARP/Privoxy/FlareSolverr） |
| grok CLI | 0.1.0 | 注册机主程序 |

---

## 网络方案

**FlClash 代理（端口 7890）** 开启 LAN 后，WSL 通过 `http://172.22.96.1:7890` 走代理出口。

---

## 配置文件

`/root/.grok/config.env` 关键配置：

```env
EMAIL_MODE=tempmail                      # 临时邮箱（无需密钥）
CLEARANCE_ENABLED=0                      # 关闭 WARP 清障
CLEARANCE_MODE=never                     # 不走 Docker 清障
CF_IMPERSONATE=chrome_131               # TLS 指纹
REGISTER_PROXY=http://172.22.96.1:7890   # 代理地址
TURNSTILE_MODE=headless                  # 无头模式
```

---

## 使用方法

### 一键启动（完整流程）
```bash
# 1. 进入 WSL
wsl -d Debian

# 2. 启动 Docker（如果没在跑）
dockerd --iptables=false --bridge=none &

# 3. 启动清障栈（如果有需要，默认已关闭）
# cd /mnt/c/Users/tuotuo/Desktop/grok-register/clearance && docker-compose up -d

# 4. 注册
grok start -t 10 --thread 2    # 注册 10 个，2 线程并发
```

### 查看状态
```bash
grok status                    # 进度、线程、当前步骤
grok logs -f                   # 跟踪日志
```

### 停止
```bash
grok stop
```

### 跑完后释放内存
```bash
# 停掉所有 Docker 容器（省 ~300MB 内存）
cd /mnt/c/Users/tuotuo/Desktop/grok-register/clearance && docker-compose down
docker rm -f grok-proxy 2>/dev/null
```

### 查看产出
```bash
# CPA JSON（探活成功）
ls /root/.grok/outputs/*/CPA/

# SSO 账号
ls /root/.grok/outputs/*/SSO/

# 纯 token（grok2api 可用）
cat /root/.grok/outputs/*/grok2api/tokens.txt
```

---

## 验证结果

| 测试项 | 结果 |
|--------|------|
| TLS 指纹 chrome_131 → x.ai | ✅ HTTP 200, 478ms |
| FetchConfig（获取 sitekey） | ✅ |
| Turnstile mint token | ✅ |
| 注册账号（1 个试跑） | ✅ SSO=1 OAuth=1 fail=0 |

---

## 网络拓扑

```
FlClash (Windows 127.0.0.1:7890)
     ↓ 开启 LAN 绑定 0.0.0.0:7890
WSL2 (172.22.96.1:7890)
     ↓
x.ai / accounts.x.ai
     ↓
TLS 指纹 chrome_131 → 注册 → OAuth → CPA JSON
```

---

## 注意事项

1. **WSL 重启后** Docker 需要重新启动：`wsl -d Debian` 进入后执行 `dockerd --iptables=false --bridge=none &`
2. **FlClash 代理** 保持开启 LAN 和运行状态
3. **注册数量** 建议 `--thread 2`，不要超过 4，避免被限
4. **内存** 注册完后记得 `docker-compose down` 停掉容器，省 ~300MB
5. **产出文件** 保存在 `/root/.grok/outputs/<run_id>/` 下