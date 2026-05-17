# 智能任务与待办管理系统 (Smart Task Dashboard)

这是一个轻量级、响应迅速的个人事务及待办任务管理系统，采用 Django (Python) 后端与 React 前端的高效架构开发。

## 快速运行

### 1. 后端服务启动
进入 `backend/todoapp` 目录：
```bash
python todo_service.py runserver
```

### 2. 前端服务启动
进入 `frontend` 目录：
```bash
npm install
npm start
```

### 3. 容器化部署
在项目根目录下，使用 Docker Compose 一键启动：
```bash
docker-compose up --build
```
