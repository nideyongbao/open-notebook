# Open Notebook - Docker Setup Guide for Beginners

> **This documentation has moved!**
> 
> This content is now available at [deployment/docker.md](../docs/deployment/docker.md)
> 
> Please update your bookmarks and links to point to the new location.

---

**Quick Links:**
- [Docker Setup Guide](../docs/deployment/docker.md) - Complete Docker setup instructions
- [Single-Container Deployment](../docs/deployment/single-container.md) - Simplified single-container setup
- [Deployment Overview](../docs/deployment/index.md) - All deployment options
- [Getting Started](../docs/getting-started/index.md) - Installation and setup guide


4️⃣ 在界面配置模型
访问 http://localhost:8502
点击 ⚙️ Settings → 🤖 Models
配置以下选项：
Provider: Ollama
Model Name: gemma3:1b
Base URL: 应自动使用环境变量中的 http://host.docker.internal:11434