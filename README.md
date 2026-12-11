# pig

> pig 微服务源码研读：OAuth2 认证中心、网关动态鉴权

上游开源项目 [pig](https://github.com/pig-mesh/pig) 的完整源码副本（浅克隆、已去 `.git`），供阅读与二次开发练习。保留原 LICENSE，版权归上游作者。

## 版本

| 部分 | 锁定提交 | 技术栈 |
|---|---|---|
| `pig/` | `742ef9cd` | Spring Boot 4.2.0 / Spring Cloud 2026.0.0 / Spring Authorization Server 7.2.0 / Vue3 |
| `ui/pig-ui/` | `c46f9131` | Vue3 |

## 目录

```
pig/   后端多模块工程
ui/pig-ui/  前端工程
docs/三个项目详解.md   功能拆解 / 实现原理 / 面试讲法 / 4 周计划（同时覆盖另外两个项目）
```

## 模块

pig-register  注册中心（Nacos，8848/9848/18080）
pig-gateway   网关（9999）：动态路由 + 鉴权
pig-auth      认证（3000）：Spring Authorization Server
pig-upms      用户权限（4000）
pig-codegen   代码生成（5003）
pig-quartz    定时任务（5007）
pig-visual-monitor 监控（5001）
pig-boot      单体形态（9999）

## 启动

1. `docker-compose.yml` 一键起 MySQL/Redis/Nacos
2. 导入 `db/` 下 SQL，启动 `pig-register` → `pig-gateway` → `pig-auth` → `pig-upms-biz`
3. `cd ui/pig-ui && npm install && npm run dev`

## 值得抄进简历的四个点

- OAuth2 授权码流程：Authorization Server 端点、token 签发、刷新
- 网关鉴权：`PermissionService` 按 URL 匹配权限，`/oauth2/**` 放行、其余校验
- 微服务 / 单体双形态：`pig-boot` 把全部模块打进一个进程
- 注意：开源版已移除多租户、数据权限、动态路由、工作流、支付，这些只存在于商业版
