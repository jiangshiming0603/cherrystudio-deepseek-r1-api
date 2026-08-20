# 使用 Cherry Studio 调用 DeepSeek-R1 API

网页端大模型在高峰期可能出现响应缓慢，同时部分在线体验页面不便保存对话或上传文件。Cherry Studio 可以统一管理多个模型提供商，并提供历史对话、联网搜索和知识库等能力。本教程介绍如何接入 SiliconFlow 的 DeepSeek-R1 API，并进一步配置知识库与 Ollama 本地模型。

## 一、创建 SiliconFlow API Key

1. 访问 [SiliconFlow](https://siliconflow.cn/zh-cn/) 并注册账号。
2. 进入控制台的 API Key 管理页面。
3. 点击创建 API Key，填写便于识别的描述。
4. 创建后立即复制并妥善保存 Key。

![创建并复制 API Key](assets/figure-02.webp)

> API Key 相当于账号密码。不要把真实 Key 写入 README、代码仓库、截图或聊天记录中。如果 Key 意外公开，应立即在控制台删除并重新创建。

API 通常按照 Token 用量计费，开始使用前应查看账户余额、模型价格和限额。

## 二、安装 Cherry Studio

1. 打开 [Cherry Studio Releases](https://github.com/CherryHQ/cherry-studio/releases)。
2. 根据操作系统和 CPU 架构下载对应安装包。
3. 完成安装并启动 Cherry Studio。

## 三、配置 DeepSeek-R1

1. 打开 Cherry Studio 的“设置”。
2. 进入“模型服务”或“模型提供商”。
3. 选择 SiliconFlow。
4. 将刚刚复制的 API Key 粘贴到密钥输入框。
5. 查看模型列表并启用 DeepSeek-R1；如果列表中没有，点击“管理”后手动添加或启用。

![在 Cherry Studio 中配置模型服务](assets/figure-04.webp)

### 设置默认模型

进入默认模型设置，根据需要把对话模型、标题生成模型等位置设置为 DeepSeek-R1 或其他合适的模型。

![设置默认模型](assets/figure-05.webp)

### 配置联网搜索

Cherry Studio 支持联网搜索。打开网络搜索设置，选择可用的搜索服务并完成相应配置。

![配置联网搜索](assets/figure-06.webp)

其余显示、代理、文件处理和上下文设置可以根据个人需求调整。

![其他设置](assets/figure-07.webp)

### 开始对话

1. 回到对话页面。
2. 在输入框附近选择当前使用的模型。
3. 选择或创建助手。
4. 输入问题并发送。
5. 后续可以在话题列表中查看该助手下保存的历史对话。

## 四、使用 BAAI/bge-m3 构建知识库

普通对话适合处理少量内容；批量阅读论文、文档或资料时，可以使用知识库。

1. 打开“知识库”页面。
2. 新建知识库并填写名称。
3. 选择嵌入模型 `BAAI/bge-m3`。
4. 导入需要检索的文档。
5. 等待文档解析和向量化完成。

![创建知识库](assets/figure-08.webp)

![选择 BAAI/bge-m3 嵌入模型](assets/figure-09.webp)

回到对话页，在输入区域选择刚创建的知识库，然后再提出需要基于文档回答的问题。

![在对话中选择知识库](assets/figure-10.webp)

## 五、使用 Ollama 本地模型构建知识库

如果不希望使用云端嵌入模型，也可以通过 Ollama 在本地部署模型。

### 1. 安装 Ollama

访问 [Ollama 官网](https://ollama.com/) 下载对应系统版本。

![Ollama 下载页面](assets/figure-12.webp)

> Ollama 本体和模型默认会占用系统盘空间。不同模型可能需要数 GB 到数十 GB，请在下载前确认磁盘空间和模型存储位置。

### 2. 下载模型

在 Ollama 模型库中选择模型，复制页面提供的模型 ID 或拉取命令。例如：

```bash
ollama pull <model-id>
```

确保 Ollama 服务正在运行，然后在终端执行命令并等待下载完成。

![在 Ollama 模型库中搜索模型](assets/figure-14.webp)

![复制模型命令](assets/figure-15.webp)

![在终端下载模型](assets/figure-16.webp)

### 3. 在 Cherry Studio 中启用 Ollama 模型

1. 打开 Cherry Studio 设置。
2. 选择 Ollama 模型服务。
3. 点击“管理”。
4. 加载刚刚下载的模型。

![在 Cherry Studio 中管理 Ollama 模型](assets/figure-17.webp)

### 4. 创建本地知识库

使用 Ollama 模型创建知识库的流程与云端模型基本相同：创建知识库、选择嵌入模型、导入文件并等待处理完成。

![选择本地嵌入模型](assets/figure-18.webp)

![导入知识库文件](assets/figure-19.webp)

![使用本地知识库](assets/figure-20.webp)

## 六、排查建议

- **模型列表为空**：先确认 API Key 是否正确，再进入“管理”手动启用模型。
- **请求失败或无响应**：检查账户余额、网络代理、模型限额和服务状态。
- **知识库无法处理文件**：确认文件格式受支持、嵌入模型可用，并查看解析任务状态。
- **Ollama 模型未出现**：确认 Ollama 服务已启动，并在终端运行 `ollama list` 检查模型是否存在。
- **本地模型速度慢**：模型参数量、内存、显存和上下文长度都会影响推理速度。

## 原文

[本地使用 Cherry Studio 调用 DeepSeek-R1 模型的 API](https://blog.csdn.net/m0_56693980/article/details/147165638)


