# RAG
Code of RAG
## 依赖功能说明
- **sentence_transformer**：加载 **embedding** 和 **cross-encoder** 模型
- **chromadb**：一个非常流行的向量数据库
- **google-genai**：Google的AI SDK，调用gemini-2.5-flash必备
- **python-dotenv**：将Gemini API Key 映射到环境变量中

## 命令行
- 初始化uv
uv init .
- uv 安装 python
uv python install 3.12.9
- 创建虚拟环境
uv venv --python 3.12.9
- 激活虚拟环境
. .venv\Scripts\activate 
- uv启动jupyter
uv run --with jupyter jupyter lab
- 切换huggingface镜像
$env:HF_ENDPOINT = "https://hf-mirror.com"
查看是否成功
$env:HF_ENDPOINT