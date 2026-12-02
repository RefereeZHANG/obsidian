## 主流的服务厂商

|    服务商    |               代表模型                |                API平台                |
| :-------: | :-------------------------------: | :---------------------------------: |
| DeepSeek  | deepseek-v4-flash、deepseek-v4-pro | https://platform.deepseek.com/usage |
|  OpenAI   |        GPT-5.4、GPT-6 Astra        |    https://platform.openai.com/     |
| Anthropic |    Claude Sonnet 4.6、Opus 4.6     |   https://console.anthropic.com/    |
|  Google   |       Gemini 3.1 Pro、Flash        |    https://aistudio.google.com/     |
|    阿里云    |              Qwen3.5              | https://bailian.console.aliyun.com/ |
|   字节跳动    |               豆包2.0               | https://console.volcengine.com/ark  |
|   智谱AI    |               GLM-5               |      https://open.bigmodel.cn/      |
## 创建API-key

我们先跟着东哥尝试使用一下 Deepseek的API，我的key存储在Googel账户的密码中。
## API 接口格式

主要有两种： **OpenAI 的 Chat Completions 接口格式** 和 **Anthropic 的 Messages 接口格式**。
DeepSeek 兼容两种格式，在[官方文档](https://api-docs.deepseek.com/zh-cn/)中写了，有两种base_url的格式，在我写这篇文章的时候刚刚推出了deepseek-v4.1-flash：
![[Pasted image 20260910172518.png]]

我们在调用模型的时候只需要切换url和API-key即可，因为现在所有厂商都会兼容这两者格式，所以我们只要选一个就行。我觉得学习这些厂商还是要看他们的自己的文档会靠谱很多。

```bash
curl -s https://api.deepseek.com/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer 你的API_KEY" \
  -d '{
    "model": "deepseek-v4-flash",
    "thinking": {"type": "disabled"},
    "messages": [
      {"role": "user", "content": "你好"}
    ]
  }'
```
上下文就是这里的message数组，一切都在围绕这个展开。解释一下上面的调用：
- -s 代表不显示进度条 后面是API-URL 
- -H代表请求头的类型，之后是API_Key
- -d 是JSON的请求体
- "model" 代表调用的模型
- "thinking" 代表是否开启思维链CoT
- "message" 代表消息，上下文
	- role代表谁发的消息：user | system | tool | assistant（代表模型的输出）
	- content就是内容

### 多轮对话

一定记住每次的API调用都是独立的，**模型没有记忆**，所以我们如果需要多轮对话，就必须把模型上次的输入和输出全部丢到下次的对话中：
看一下这个 `messages` 数组的结构：每一轮对话就是一条 `user` 消息加一条 `assistant` 消息，像三明治一样交替排列。最后追加一条新的 `user` 消息就是当前的提问。模型读到这个数组，就好像经历了整段对话一样。
所以所谓的「多轮对话」，本质上就是你每次发请求时，把所有聊天记录重新发一遍。**模型是无状态的，所有「记忆」都在你手动拼的 `messages` 数组里**。
在网页端我们聊天感觉他是有记忆的是因为厂商的客户端在台后为我们维护了这样一个message数组。所有的AI产品都是这样没有一点例外。
## LLM的度量单位：一切都是token

我们可以把刚刚提问的回答贴出来看一下：
```JSON
{"id":"98090168-de1f-432d-b16e-7cfe3820f18a",
	"object":"chat.completion",
	"created":1789033727,
	"model":"deepseek-flash",
	"choices": [
	    {
	      "index": 0,
	      "message": {
	        "role": "assistant",
	        "content": "你好，小明！👋 作为同行，很高兴认识你。程序员的世界里，我们经常遇到各种挑战和乐趣。你现在在做什么项目？是前端、后端、全栈，还是对某个特定领域（比如AI、游戏开发、云计算）特别感兴趣？"
	      },
	      "finish_reason": "stop"
	    }
	  ],
	"usage": {
		"prompt_tokens": 9,
	    "completion_tokens": 105,
	    "total_tokens": 114,
	    "prompt_tokens_details": {"cached_tokens": 0},
	    "prompt_cache_hit_tokens": 0,
	    "prompt_cache_miss_tokens": 9
	}
```
我们可以发现usage中的部分字段代表：
- `prompt_tokens` 输入的token，也就是我们输入的message数组被拆分成多少token
- `completion_tokens `输出的token，也就是模型返回给我们的消息的token
- `total_tokens `是二者之和
对话越多，token越长，花钱越多。输入输出根据ds的文档显示，计价方式是不同的。
- `prompt_cache_hit_tokens` 命中缓存的token数量
- `prompt_cache_miss_tokens` 是**没命中、需要从头计算**的 token 数
为什么要有**Prompt Cache** (提示缓存)？
想一下多轮对话的场景：每一轮请求的 `messages` 前半部分（之前的对话历史）都是一样的，只有最后一条新消息不同。前缀都一样，那把前缀的计算结果缓存起来，下一次请求只计算新增的部分就行了。
要理解复用，先要明白LLM生成下一个词的基本过程。生成下一个词时，模型需要计算输入序列中每一个词的注意力（Attention）。这个计算会为每个词产生一对向量：K（Key） 和 V（Value）。 在没有缓存的普通多轮对话中，每一轮新请求，模型都会重新计算整个 messages 历史（包括前缀）的 K 和 V。 因为LLM的注意力机制是“因果”的，每个位置的表示只依赖于它之前的内容。因此，只要对话前缀的 token 序列完全一样，之前计算出的中间结果（K和V）就是不变的，可以直接拿出来复用。

缓存的写入：有的厂商收费，有的不收费。ds是不收费的。

## 总结

ChatGPT、Claude，以及各种 AI 编程工具，底层都是一个Http请求，一个message数组。它们做的事情无非是帮你维护 `messages` 数组，再加上一些上下文管理策略（什么时候该压缩历史、什么信息要保留、什么可以丢掉），让 LLM 在有限的上下文窗口里尽可能聪明地工作。大道至简，朴实无华。
**LLM 是基座，Agent 是围绕 LLM 的一套工程体系。**