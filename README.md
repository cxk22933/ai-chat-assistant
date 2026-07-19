# 🧠 AI 智能对话助手

> 一个基于 Spring Boot + DeepSeek API 的全栈 AI 聊天应用，支持多轮对话上下文、历史记录持久化，已 Docker 容器化部署。

## ✨ 在线体验

🌐 http://47.236.111.250:8080/index.html

> 服务器为轻量配置，首次加载可能需要几秒钟，请耐心等待。

## 🚀 功能特性

- 🤖 **智能问答**：基于 DeepSeek 大模型，回答自然流畅
- 💬 **多轮对话**：AI 能记住上下文，连续对话不"失忆"
- 📚 **历史记录**：刷新页面自动加载历史对话
- 📋 **一键复制**：点击复制按钮，快速复制 AI 回复
- 🔄 **重置对话**：一键清空对话，开启新会话
- 🗄️ **持久化存储**：所有对话存入 MySQL，数据不丢失
- 🐳 **容器化部署**：Docker 一键启动，快速部署
- 🌐 **公网访问**：部署在阿里云，24 小时在线

## 🛠️ 技术栈

| 类别 | 技术 |
|------|------|
| 后端框架 | Spring Boot 3.4 |
| AI 接口 | DeepSeek API |
| 数据库 | MySQL 8.0 |
| ORM | Spring Data JPA |
| 前端 | HTML + CSS + JavaScript |
| 容器化 | Docker + Docker Compose |
| 部署 | 阿里云轻量应用服务器 |

## 📁 项目结构
demo/
├── src/
│ └── main/
│ ├── java/
│ │ └── com/example/demo/
│ │ ├── config/ # 配置类
│ │ ├── controller/ # 控制器
│ │ ├── dto/ # 数据传输对象
│ │ ├── entity/ # 实体类
│ │ ├── repository/ # 数据访问层
│ │ ├── service/ # 业务逻辑层
│ │ └── util/ # 工具类
│ └── resources/
│ └── static/
│ └── index.html # 前端页面
├── Dockerfile
├── docker-compose.yml
└── pom.xml

## 🏃 本地运行

### 前置条件

- JDK 11 或更高版本
- Maven
- MySQL 8.0

### 步骤

**1. 克隆项目**

```bash
git clone https://github.com/cxk22933/ai-chat-assistant.git
cd ai-chat-assistant
2. 配置数据库

创建数据库 ai_demo，修改 application.yml 中的数据库密码。

3. 配置 API Key

在 application.yml 中填写你的 DeepSeek API Key。

4. 启动项目
mvn clean package -DskipTests
java -jar target/demo-0.0.1-SNAPSHOT.jar
5. 访问

打开浏览器：http://localhost:8080/index.html
🐳 Docker 部署
mvn clean package -DskipTests
docker-compose up -d --build
docker logs -f demo
🔑 API 接口
接口	方法	说明
/api/chat/send	POST	发送消息
/api/chat/history	GET	获取历史记录
📄 许可证
MIT License

👨‍💻 作者
cxk22933

🙏 致谢
DeepSeek 提供大模型 API

Spring Boot 提供后端框架
