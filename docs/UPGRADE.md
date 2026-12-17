# loomy2api 升级指南

本文以 Docker Compose 部署为主，按 **备份 → 切换版本 → 重建 → 验证 → 回滚** 的顺序执行。目标是升级代码和镜像，同时保留 `accounts.json`、`config.json`、登录态和日志。

> 原则：运行时数据在 `data/`，不要用 `docker compose down -v`，不要覆盖 `data/config.json` 和 `data/accounts.json`，不要只凭容器 `healthy` 判断升级成功。

---

## 0. 升级前必须确认

在项目根目录执行：

```bash
cd /Users/liujiaming/Ai/project/loomy2api

git status --short --branch
git remote -v
git branch -vv

docker compose ps
docker compose config
docker inspect loomy2api \
  --format 'Image={{.Image}} Health={{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}} Restarts={{.RestartCount}} Cmd={{json .Config.Cmd}} Ports={{json .HostConfig.PortBindings}}'
```

确认以下事项：

- Git 工作区没有未提交改动；有改动先备份或提交。
- 明确升级目标分支，通常为 `main`。
- 明确端口策略：
  - 只允许本机访问：`127.0.0.1:17890:17890`
  - 允许局域网访问：`0.0.0.0:17890:17890`，并确认 `config.json` 已设置 `api_keys`
- 运行中的容器参数必须与 `docker compose config` 一致；不一致时先核对 `command`、端口和挂载，避免重建后配置来源变化。
- 当前服务健康，或至少已知当前故障，不要带着未知故障直接升级。

检查当前健康状态：

```bash
curl --noproxy '*' -sS http://127.0.0.1:17890/health | python3 -m json.tool
```

---

## 1. 做可回滚快照

备份必须放在 `data/` 之外，避免容器通过 `./data:/data` 挂载看到备份目录。

```bash
cd /Users/liujiaming/Ai/project/loomy2api

STAMP=$(date '+%Y%m%d-%H%M%S')
BACKUP="/Users/liujiaming/Ai/project/loomy2api-backups/pre-upgrade-$STAMP"
mkdir -p "$BACKUP"

cp -a data "$BACKUP/data"
cp -a state "$BACKUP/state"

git rev-parse HEAD > "$BACKUP/git-head.txt"
git status --short --branch > "$BACKUP/git-status.txt"
docker inspect loomy2api > "$BACKUP/docker-inspect.json"
docker compose config > "$BACKUP/compose-config-before.yml" 2>&1

# 记录旧镜像 ID，回滚时会用到
docker inspect loomy2api --format '{{.Image}}' > "$BACKUP/old-image-id.txt"

chmod -R go-rwx "$BACKUP"

printf 'backup=%s\n' "$BACKUP"
du -sh "$BACKUP"
shasum -a 256 \
  "$BACKUP/data/accounts.json" \
  "$BACKUP/data/config.json" \
  "$BACKUP/state/usage.jsonl" 2>/dev/null || true
```

建议另外给**当前正在运行的镜像**打一个回滚标签（不要直接给 `latest` 打标签，重建后 `latest` 可能已指向新镜像）：

```bash
CURRENT_IMAGE=$(docker inspect loomy2api --format '{{.Image}}')
docker image tag "$CURRENT_IMAGE" loomy2api:rollback
```

> `data/accounts.json` 含账号、密码和 session；备份目录必须限制为当前用户可读。不要把备份提交到 Git。

---

## 2. 切换到升级目标版本

先确认目标分支和提交：

```bash
git switch main
git status --short --branch
git log -5 --oneline --decorate
```

如果本地 `main` 落后于远端：

```bash
git pull --ff-only
```

不要在有未提交改动时强制切换或覆盖分支。

---

## 3. 重建镜像并替换容器

```bash
docker compose build --pull
docker compose up -d
```

不要执行：

```bash
docker compose down -v
```

`-v` 会删除卷；本项目虽然主要使用 bind mount，但仍应避免误删运行数据。

检查容器状态：

```bash
docker compose ps

docker inspect loomy2api \
  --format 'Health={{.State.Health.Status}} Restarts={{.RestartCount}} OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}} Cmd={{json .Config.Cmd}} Ports={{json .HostConfig.PortBindings}}'
```

等待健康检查：

```bash
for i in {1..12}; do
  status=$(docker inspect loomy2api --format '{{if .State.Health}}{{.State.Health.Status}}{{else}}none{{end}}')
  printf '%s health=%s\n' "$(date '+%H:%M:%S')" "$status"
  [ "$status" = healthy ] && break
  [ "$status" = unhealthy ] && break
  sleep 5
done
```

---

## 4. 部署后验证

### 4.1 健康接口

```bash
curl --noproxy '*' -sS http://127.0.0.1:17890/health | python3 -m json.tool
```

预期至少包含：

```json
{
  "status": "ok",
  "healthy": 1,
  "total": 1,
  "usable_accounts": 1,
  "auth_required": true
}
```

### 4.2 认证仍然生效

未带 API Key 请求模型列表应返回 `401`：

```bash
curl --noproxy '*' -sS \
  -o /tmp/loomy-unauth.json \
  -w 'HTTP %{http_code}\n' \
  http://127.0.0.1:17890/v1/models

cat /tmp/loomy-unauth.json
```

### 4.3 账号和配置没有丢失

```bash
python3 - <<'PY'
import json
from pathlib import Path

cfg = json.loads(Path("data/config.json").read_text())
accounts = json.loads(Path("data/accounts.json").read_text())["accounts"]

print("api_keys:", len(cfg.get("api_keys") or []))
print("panel_password_set:", bool(cfg.get("panel_password")))
for account in accounts:
    print(account.get("name"), "enabled=", account.get("enabled"))
PY
```

### 4.4 触发一次面板状态刷新

使用配置中的 API Key 读取面板状态，只打印汇总，避免把密钥输出到终端：

```bash
python3 - <<'PY'
import json
import urllib.request

cfg = json.load(open("data/config.json"))
key = (cfg.get("api_keys") or [""])[0]
req = urllib.request.Request(
    "http://127.0.0.1:17890/api/panel/state",
    headers={"x-api-key": key},
)
with urllib.request.urlopen(req, timeout=15) as response:
    data = json.load(response)

print("totals:", data.get("totals"))
for account in data.get("accounts", []):
    print({
        "name": account.get("name"),
        "enabled": account.get("enabled"),
        "available": account.get("available"),
        "login_state": account.get("login_state"),
        "in_cooldown": account.get("in_cooldown"),
        "in_breaker": account.get("in_breaker"),
        "model_cooldowns": account.get("model_cooldowns"),
    })
PY
```

### 4.5 容器内代码与仓库一致

```bash
for file in \
  loomy2api/server.py \
  loomy2api/panel.py \
  loomy2api/login_flow.py \
  loomy2api/web/app.js \
  loomy2api/web/login-link.html
do
  host_hash=$(shasum -a 256 "$file" | awk '{print $1}')
  container_hash=$(docker exec loomy2api sha256sum "/app/$file" | awk '{print $1}')
  if [ "$host_hash" = "$container_hash" ]; then
    printf '%-36s SAME\n' "$file"
  else
    printf '%-36s DIFF\n' "$file"
  fi
done
```

如果出现 `DIFF`，说明容器不是由当前工作区构建的，不要把它当作升级成功。

### 4.6 查看启动日志

```bash
docker logs --tail 120 loomy2api
tail -n 50 data/logs/gateway.log
```

正常启动应看到：

```text
账号池载入 N 个账号
上游模型列表已刷新
loomy2api 已启动 / listening
```

---

## 5. 回滚

回滚分两种情况：只回滚代码，或同时恢复数据。

### 5.1 只回滚镜像（数据不回滚）

使用升级前记录的旧镜像 ID：

```bash
# 将这里替换成第 1 步输出的实际路径
BACKUP=/Users/liujiaming/Ai/project/loomy2api-backups/pre-upgrade-20261217-155900
OLD_IMAGE=$(cat "$BACKUP/old-image-id.txt")

docker image tag "$OLD_IMAGE" loomy2api:latest
docker compose up -d --no-build --force-recreate
```

然后重新执行第 4 节的健康、认证和代码哈希检查。

### 5.2 同时恢复数据

只有确认 `accounts.json`、`config.json` 或日志被破坏时才恢复数据。恢复数据会丢掉升级后产生的账号变更，执行前先停容器：

```bash
# 将这里替换成第 1 步输出的实际路径
BACKUP=/Users/liujiaming/Ai/project/loomy2api-backups/pre-upgrade-20261217-155900

docker compose stop
cp -a "$BACKUP/data/." data/
cp -a "$BACKUP/state/." state/
docker compose up -d
```

恢复后重点核对：

```bash
python3 -m json.tool data/config.json >/dev/null
python3 -m json.tool data/accounts.json >/dev/null
curl --noproxy '*' -sS http://127.0.0.1:17890/health | python3 -m json.tool
```

---

## 6. 常见问题

### 容器是 `healthy`，但客户端仍报错

`/health` 只反映本地账号池，不代表上游模型此刻可用。检查：

```bash
tail -n 200 data/logs/gateway.log
```

重点看：

- `401/403`：session 失效，需要续期或重新登录；
- `429`：上游模型级限流，不要反复续期/重登；
- `502/504`：上游或链路异常，等待冷却并检查网络；
- `model_cooldowns`：该账号对该模型正在冷却，换模型或等待。

### 日志里大量 `/favicon.ico` 401

这是当前已知的日志噪声，不代表升级失败。浏览器请求 favicon 时会经过鉴权并被记录为 401，可在后续版本中把 favicon 放到鉴权前处理。

### 面板“用量”数据在重建后消失

当前版本把用量写到容器内 `/app/state/usage.jsonl`，而 compose 只挂载了 `/data`。这是已知限制，升级不会自动修复；在修复前不要把面板用量当作持久账本。

### 日志时间和本机时间相差 8 小时

容器默认使用 UTC。日志中的 `07:20` 对应北京时间 `15:20`。如果希望统一，可在 compose 增加：

```yaml
environment:
  TZ: Asia/Shanghai
```

修改时区不会改变已有的自动签到逻辑；签到仍按 UTC 00:30 执行。

### 端口暴露与预期不一致

先执行：

```bash
docker compose config | sed -n '1,80p'
docker inspect loomy2api --format '{{json .HostConfig.PortBindings}}'
```

如果需要仅本机访问，compose 应使用：

```yaml
ports:
  - "127.0.0.1:17890:17890"
```

如果需要局域网访问，使用：

```yaml
ports:
  - "0.0.0.0:17890:17890"
```

并在 `data/config.json` 中设置 `api_keys`，不要把无认证的管理接口直接暴露到不可信网络。

---

## 7. 升级完成清单

- [ ] 已生成 `data/`、`state/`、Git HEAD 和旧镜像 ID 快照
- [ ] 已确认目标分支和提交
- [ ] 已确认 `docker compose config` 的端口、command、挂载
- [ ] 已执行 `docker compose build --pull`
- [ ] 已执行 `docker compose up -d`
- [ ] 容器 `healthy`，`RestartCount=0`
- [ ] `/health` 返回 `status=ok`
- [ ] 未授权请求仍返回 `401`
- [ ] `accounts.json` 和 `config.json` 保留
- [ ] 面板状态能刷新出账号余额
- [ ] 容器内代码哈希与仓库一致
- [ ] 已查看启动日志和最近错误日志
- [ ] 已知晓回滚命令和备份路径
