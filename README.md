# LangChain Learning & Practice Repository

This repository documents my journey learning and practicing LangChain, a powerful framework for building applications with Large Language Models (LLMs). The project is organized into progressive sections, each focusing on different aspects of LangChain.

## 📚 Learning Approach

I'm taking a hands-on, progressive learning approach:

1. **Start Simple**: Begin with basic LLM interactions
2. **Build Complexity**: Gradually move to more advanced concepts
3. **Multiple Providers**: Experiment with different model providers (OpenAI, Anthropic, Google, Hugging Face)
4. **Local vs API**: Compare cloud-based APIs with local model execution
5. **Practical Examples**: Each script demonstrates a specific concept or use case

## 🗂️ Project Structure

```
langchain_models/
├── 1.LLMS/              # Basic LLM interactions
├── 2.ChatModels/        # Chat model implementations
├── 3.EmbeddedModels/    # Embedding models for vector operations
├── requirements.txt     # Python dependencies
└── README.md           # This file
```

## 📖 Sections Overview

### 1. LLMs (`1.LLMS/`)
**Focus**: Basic LLM (Large Language Model) interactions
- Simple text generation
- Understanding the fundamental LLM interface
- Basic prompt handling

**Files**:
- `1_llm_demo.py` - Basic LLM demonstration

### 2. Chat Models (`2.ChatModels/`)
**Focus**: Chat-based model interactions with multiple providers
- Structured conversation handling
- System and user messages
- Multiple provider integrations

**Files**:
- `1_chatmodel_openai.py` - OpenAI chat model
- `2_chatmodel_anthropic.py` - Anthropic Claude chat model
- `3_chatmodel_google.py` - Google Gemini chat model
- `4_chatmodel_hf_api.py` - Hugging Face API chat model
- `5_chatmodel_hf_local.py` - Local Hugging Face chat model

**Key Learnings**:
- Difference between LLMs and Chat Models
- Message formatting (system, user, assistant)
- API vs local model execution
- Provider-specific configurations

### 3. Embedded Models (`3.EmbeddedModels/`)
**Focus**: Text embeddings for vector operations
- Converting text to numerical vectors
- Single query embeddings
- Batch document embeddings
- Local embedding models

**Files**:
- `1_embedding_openai_query.py` - Single query embedding with OpenAI
- `2_embedding_openai_docs.py` - Multiple document embeddings
- `3_embedding_hf_local.py` - Local Hugging Face embeddings

**Key Learnings**:
- Embedding dimensions and their impact
- `embed_query()` vs `embed_documents()`
- Vector representations for similarity search
- Local embedding model setup

## 🚀 Setup Instructions

### Prerequisites
- Python 3.11+
- pip (Python package manager)

### Installation

1. **Clone or navigate to the repository**:
   ```bash
   cd langchain_models
   ```

2. **Create a virtual environment**:
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**:
   - On macOS/Linux:
     ```bash
     source venv/bin/activate
     ```
   - On Windows:
     ```bash
     venv\Scripts\activate
     ```

4. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up environment variables**:
   Create a `.env` file in the root directory with your API keys:
   ```env
   OPENAI_API_KEY=your_openai_key_here
   ANTHROPIC_API_KEY=your_anthropic_key_here
   GOOGLE_API_KEY=your_google_key_here
   HUGGINGFACEHUB_API_TOKEN=your_hf_token_here
   ```

## 🎯 Running the Examples

Each script can be run independently:

```bash
# Example: Run OpenAI chat model
python 2.ChatModels/1_chatmodel_openai.py

# Example: Run embedding example
python 3.EmbeddedModels/1_embedding_openai_query.py
```

## 🔑 Key Concepts Learned

### LLMs vs Chat Models
- **LLMs**: Simple text-in, text-out models. Good for completion tasks.
- **Chat Models**: Structured conversation models with message roles (system, user, assistant). Better for interactive applications.

### Embeddings
- Convert text into numerical vectors
- Enable semantic search and similarity matching
- Essential for RAG (Retrieval Augmented Generation) applications

### Provider Differences
- **OpenAI**: Industry standard, reliable, paid API
- **Anthropic**: Strong safety features, Claude models
- **Google**: Gemini models, good for multimodal tasks
- **Hugging Face**: 
  - API: Access to many models via API
  - Local: Run models on your machine (requires PyTorch)

## 🛠️ Technologies Used

- **LangChain**: Core framework for LLM applications
- **OpenAI**: GPT models via API
- **Anthropic**: Claude models
- **Google**: Gemini models
- **Hugging Face**: Open-source models (API and local)
- **PyTorch**: For local model execution
- **Transformers**: Hugging Face model library

## 📝 Notes

- All scripts use `python-dotenv` to load API keys from `.env` file
- Local models require significant RAM and may need GPU for better performance
- API-based models require internet connection and valid API keys
- Some Hugging Face models are "gated" and require authentication

## 🎓 Learning Path

1. ✅ **Started with basic LLM interactions**
2. ✅ **Explored chat models with multiple providers**
3. ✅ **Learned about embeddings and vector representations**
4. 🔄 **Next steps**: 
   - Chains and agents
   - Memory management
   - RAG (Retrieval Augmented Generation)
   - Tool calling and function calling

## 💡 Tips

- Always activate your virtual environment before running scripts
- Check your `.env` file if you get authentication errors
- For local models, ensure you have enough RAM/GPU memory
- Start with API-based models before moving to local execution

## 📚 Resources

- [LangChain Documentation](https://python.langchain.com/)
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [Hugging Face Documentation](https://huggingface.co/docs)

---

**Happy Learning! 🚀**
