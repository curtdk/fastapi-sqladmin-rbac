# FastAPI + SQLAdmin RBAC 后台模板 — 带细粒度权限的管理系统骨架

> 一个可直接复用的**后台管理系统脚手架**：FastAPI + SQLAdmin + JWT 认证 + RBAC 角色权限（按动作/资源细粒度校验）。做过真实业务，权限模型经过实战检验。

![管理后台真实截图](screenshots/product.png)

> 截图来自真实测试站点 `demo01.admin.tatagogo.com` 的登录后首页。

## 核心功能

| 模块 | 能力 | 亮点 |
|---|---|---|
| JWT 认证 | 登录/刷新、密码哈希、Token 依赖注入 | 无状态鉴权，前后端分离友好 |
| RBAC 权限 | User / Role / Permission 三级模型 | 按 `action:resource` 细粒度校验，不是简单角色开关 |
| SQLAdmin 集成 | 自定义 `AuthenticationBackend` + `ModelView` | 后台菜单/增删改查按权限动态可见 |
| 业务模型 | Product / Order 等示例模型 | 可直接替换成自己的业务表 |
| 部署工具 | 文件上传 + 远程安装脚本 | 便于快速部署到服务器 |

## 架构

```
登录 → JWT → AuthenticationBackend → 当前用户 + 权限集
                    │
                    ▼
         SQLAdmin ModelView（按权限控制）
         is_visible / can_create / can_edit / can_delete
```

## 精选源码（脱敏摘录）

> 展示片段，非完整可运行源码。

- [`examples/auth-rbac.py`](examples/auth-rbac.py) — JWT 认证与权限依赖
- [`examples/admin-rbac.py`](examples/admin-rbac.py) — SQLAdmin 权限视图
- [`examples/models.py`](examples/models.py) — RBAC 与业务数据模型

## 技术栈
Python · FastAPI · SQLAdmin · SQLAlchemy · JWT · RBAC

## 联系 / 定制
需要带权限体系的管理后台、或想把这套骨架接到你的业务上，欢迎联系：
- 邮箱：**942233@qq.com**

---
*本项目为作品集展示，完整代码与商业授权请联系。*

### 联系我

📧 邮箱：**942233@qq.com** · 💬 微信：扫码（手机/微信同号 19339990990）

<img src="screenshots/wechat-qrcode.jpg" alt="微信二维码" width="180">

