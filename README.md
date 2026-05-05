# Rest Snippets API

基于 Django REST Framework 开发的代码片段托管系统。

### 🚀 技术亮点
- **深度序列化**：使用 `ModelSerializer` 实现了复杂对象的高效转换。
- **权限隔离**：自定义 `IsOwnerOrReadOnly` 权限类，确保数据安全性。
- **自动化高亮**：集成 Pygments 实现代码段的自动渲染与高亮输出。
- **标准规范**：严格遵循 RESTful 设计原则，支持 HATEOAS 自描述接口。

### 🛠️ 快速启动
1. 安装依赖：`pip install -r requirements.txt`
2. 数据库迁移：`python manage.py migrate`
3. 启动服务：`python manage.py runserver`
