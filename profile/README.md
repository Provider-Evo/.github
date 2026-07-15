<div align="center">

![Provider-Evo Banner](https://capsule-render.vercel.app/api?type=waving&color=0:4F46E5,100:06B6D4&height=200&section=header&text=Provider-Evo&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Plugin-driven%20LLM%20Provider%20Gateway&descAlignY=58&descSize=18)

![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&pause=1000&color=06B6D4&center=true&vCenter=true&width=600&lines=Provider-V2+%E2%80%94+%E6%92%92%E7%94%9F%E6%80%81%E7%BB%84%E4%BB%B6%E9%80%81%E4%BB%B7%E6%89%8B%E4%BC%88;Plugin+Architecture+%7C+aiohttp+Runtime;29%2B+Platform+Adapters+%7C+Tool+Protocol+Extensions)

[![GitHub followers](https://img.shields.io/github/followers/nichengfuben?style=social)](https://github.com/nichengfuben)
[![provider-v2 stars](https://img.shields.io/github/stars/Provider-Evo/provider-v2?style=social)](https://github.com/Provider-Evo/provider-v2)
[![provider-v2 forks](https://img.shields.io/github/forks/Provider-Evo/provider-v2?style=social)](https://github.com/Provider-Evo/provider-v2)

</div>

---

### 🌟 核心项目 | Core Project

**[provider-v2](https://github.com/Provider-Evo/provider-v2)** — 插件化 LLM Provider 网关运行时骨架，基于纯 `aiohttp.web` 服务端。

[![Release](https://img.shields.io/github/v/release/Provider-Evo/provider-v2)](https://github.com/Provider-Evo/provider-v2/releases)
[![Issues](https://img.shields.io/github/issues/Provider-Evo/provider-v2)](https://github.com/Provider-Evo/provider-v2/issues)
[![License](https://img.shields.io/github/license/Provider-Evo/provider-v2)](https://github.com/Provider-Evo/provider-v2/blob/main/LICENSE)

---

### 🛠️ 生态系统 | Ecosystem

| 仓库 | 说明 |
|---|---|
| [provider-sdk](https://github.com/Provider-Evo/provider-sdk) | 插件开发 SDK，`ProviderPlugin` 基类与扩展点 |
| [provider-docs](https://github.com/Provider-Evo/provider-docs) | 文档站点（Astro + MkDocs） |
| [plugin-repo](https://github.com/Provider-Evo/plugin-repo) | 插件分发目录 |

---

### 🧩 平台适配器 | Platform Adapters (29)

覆盖对话模型、翻译、语音合成、工具协议等场景：

`Aitianhu2` `Apiairforce` `Azuretranslate` `Caiyuesbk` `Cerebras` `Cfplayground` `Chatmoe` `Chutes` `Cloudflare` `Codebuddy` `Coplan-Util` `Cursor` `Deepl` `Deepseek` `Edgetts` `Fncall-Util` `Googletranslate` `Gtts` `N1n` `Noobkeys` `Nvidia` `Ollama` `Openaifm` `Openrouter` `Perplexity` `Qwen` `Webui-Util` `Yandextranslate` `Zen`

每个适配器仓库遵循统一约定：`_manifest.json` + `plugin.py`（`create_plugin()` 工厂）+ `pyproject.toml` + `tests/`。

---

### 🛠️ 技术栈 | Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![aiohttp](https://img.shields.io/badge/aiohttp-2C5BB4?style=flat&logo=python&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)
![Loguru](https://img.shields.io/badge/Loguru-4B8BBE?style=flat)

---

<div align="center">

Built with 💖 by the Provider-Evo maintainers

</div>
