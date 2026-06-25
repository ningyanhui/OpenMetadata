# AGENTS.md

## Cursor Cloud specific instructions

OpenMetadata（fork，版本 `1.3.0-SNAPSHOT`）是一个完整平台：Java（Dropwizard）服务 + React UI + Python ingestion，依赖 MySQL 与 Elasticsearch。

### 关键前提（已通过 VM 快照预置，无需重装）
- JDK 17：`/usr/lib/jvm/java-17-openjdk-amd64`（默认 `java` 是 21；构建必须把 `JAVA_HOME` 指向 17，因为 `pom.xml` 的 source/target 为 17）。
- Maven 3.8.7、MySQL 8、Elasticsearch 8.10.2（解压在 `/home/ubuntu/elasticsearch-8.10.2`，已设 `xpack.security.enabled=false`、`discovery.type=single-node`、堆 1g）。
- 不能用 docker compose 跑：本机未装 Docker，且该 SNAPSHOT 版本的预构建镜像在 docker.getcollate.io（需鉴权）与 Docker Hub（旧版本已清理）均不可拉取。必须从源码构建运行。

### 构建后端（产物 dist）
```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
set +H   # 必须：mvn 参数里的 '!openmetadata-ui' 会触发 bash 历史展开
mvn -q -DskipTests -DonlyBackend clean package -pl '!openmetadata-ui'
```
产物：`openmetadata-dist/target/openmetadata-1.3.0-SNAPSHOT.tar.gz`（解压后含 `bin/`、`bootstrap/`、`conf/`）。Maven 依赖缓存 `~/.m2` 已随快照保留，重建较快。该 Maven 构建较重且偏脆弱，**不要**放进启动更新脚本。

### 启动依赖服务（每次新会话需手动拉起，不会自启）
- MySQL：`sudo service mysql start`。已创建库 `openmetadata_db` 与用户 `openmetadata_user`/`openmetadata_password`（与 `conf/openmetadata.yaml` 默认值一致）。
- Elasticsearch：`cd /home/ubuntu/elasticsearch-8.10.2 && ES_JAVA_OPTS="-Xms1g -Xmx1g" ./bin/elasticsearch`（监听 9200，无鉴权）。

### 迁移 + 启动服务（在解压后的 dist 目录内）
```
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
./bootstrap/bootstrap_storage.sh migrate-all     # 首次或升级时执行，幂等
./bin/openmetadata-server-start.sh conf/openmetadata.yaml
```
- API: `http://localhost:8585`，admin/健康检查端口 `8586`：`curl localhost:8586/healthcheck`。
- 鉴权：默认 basic auth。脚本化调用 API 时可直接用 `docker/run_local_docker.sh` 中内置的 ingestion-bot 开发 JWT（与 `conf/private_key.der` 默认密钥匹配，`kid=Gb389a-9f76-gdjs-a92j-0242bk94356`），例如：
  `curl -H "Authorization: Bearer <token>" http://localhost:8585/api/v1/system/version`。

### UI（可选，较重）
- 上述命令用 `-pl '!openmetadata-ui'` 跳过了 UI，server 不会托管前端页面。
- 本地起 UI 需：`make generate`（datamodel/antlr 代码生成，依赖 ingestion 的 Python venv）后 `cd openmetadata-ui/src/main/resources/ui && yarn install && yarn start`。
