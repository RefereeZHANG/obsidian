# Part 1：单Agent
完成一个可以调用模型、执行自定义工具、输出结构化 JSON 的单 Agent 程序。清单如下：
- [ ] 模型的基础设置，环境变量和虚拟环境的准备 -> 借助vscode
- [ ] 简单调用模型
- [ ] 处理模型的返回值，理解AIMessage的含义
- [ ] 
## 理论学习
在[Langchain的官方教程](https://docs.langchain.com/oss/python/langchain/agents)中，`Core components`章节中，先是总览的介绍了Agent的情况，说明了Agent初始和调用过程中需要的部分，这也就涵盖了后面的6大组件，所以先总览的阅读完毕Agent这一节，然后开始一部分一部分的看各个组件，其实各个组件并不是各自独立，学习过程中也涉及到其他组件，所以需要前后贯通看。我的建议是先全部通读一次文章，之后在根据代码中的流程一步一步去看。[中文教程](https://langchain-zh.cn/oss/python/langchain/agents)
基本流程衍生出的学习的路线：
- 获取环境中的模型参数，这是最基本的，包括虚拟环境的搭建。可以参考[[基础部分]]
- 初始化模型：会涉及到`Model`模块，初始化模型该使用什么函数，传入哪些参数，模型可以自己直接invoke，并不是非要agent，所以模型也可以直接调用。
- 工具的使用：工具怎么自定义，怎么使用。
- 创建Agent：函数需要哪些参数，提示词怎么写
	- prompt，Message：各自有什么类型，怎么写，含义是什么。
	- [pydantic](基础部分#^4bf885) 帮助下实现的 Structure output
- 调用Agent：invoke接收哪些参数，怎么做的。
	- 理解工具具体在Agent的使用，理解ReAct范式是怎么处理的
	- 知道返回的结构是什么样子的，怎么处理
	- 会引出Agent的记忆怎么办，短期记忆等，这是单独的一块
	- 当Agent反应较长，需要流式输出，怎么写。
### Message 消息
为了告诉LLM当前的对话状态，LangChain规定了一种数据结构Messgae，携带了所需的内容和元数据，是Langchain规定的模型上下文的基本单位。Messsage对象中有以下几个属性：
- Role：角色，告诉模型消息时有谁发出的
- Content：内容，模型的实际内容
- Metadata：元数据，可选择性的填写，消息ID，token使用量等
这样做的好处是，一种标准的消息类型，适用于所有厂商，行为一致。
#### 代码中哪里使用Message？
一般来说，我们在agent或者model的invoke的函数参数中，传入Message，有三种方式：
1. string直接传：适合不需要上下文的，不需要保留历史的简单生成任务。
		`response = model.invoke("Write a haiku about spring")`
2. **list传**：传入一个messages类型的列表，适合多轮对话，处理Sysprompt，以及多模态的数据。推荐使用。
		`messages = [ SystemMessage("You are a poetry expert"), HumanMessage("Write a haiku about spring"), AIMessage("Cherry blossoms bloom...") ]`
		这里的message的类型下面会讲到
3. 字典类型传：传入一个字典类型的列表，就是最原始的方法
#### 消息类型
- **System message**：
	- 定义系统提示词，设定人设，确立回复的基本原则。
	- `sys_msg = SystemMessage("""...""")`
- **Human message**：
	- 代表用户的输入和交互，可以包含多模态的内容
	- `human_msg = HumanMessage( content="Hello!",`id="")
	- `human_msg = HumanMessage( "What is machine learning?")
- **AI message**：
	- 代表模型调用的输出结果，包含多模态数据，工具调用以及元数据
	- 通过invoke，模型每次返回的就是AImessage类型的数据。
	- 工具调用的结构：name，args，id
	- 元数据：`usage_mtadata`里面有token的情况
- **Tool message**：
	- 将单次工具执行的结果传回给模型。包含`content`和`tool_call_id`
	- `tool_call_id`：必须和上面的AImessage中的工具调用的id对的上，一模一样。
### 工具
#### 创建工具
使用`@tool` 装饰器：
- 函数的文档字符串是默认的工具描述
- 参数的类型提示必须要有
- `@tool`后面加上工具名称和description。
- 可以利用`pydantic` 来处理复杂的输入
	`@tool(args_schema=WeatherInput)`，这里的`WeatherInput`是用pydantic实现的一个类。如果这个不会看一下，前面[这篇文章](基础部分#^4bf885)。
- PS：`config` 和 `runtime` 是保留参数，不可以当作工具的参数名
#### 访问上下文 TODO

### 流式输出
Langchain提供了三种流模式：
 - `updates`：在每个智能体步骤后流式传输状态更新。如果同一步骤中有多个更新（例如，运行了多个节点），这些更新将分别流式传输。
 - `messages`：流式传输来自任何调用 LLM 的图节点的 `(token, metadata)` 元组。就是一个token一个token的往外奔。
 - `custom`：使用流写入器从您的图节点内部流式传输自定义数据。自己在工具函数中定义什么为一个流，自己处理。

## 实操
- `/src/llm_test.py`：这里初始化了一个模型，把ds的思考模式关闭了(否则后面会遇到报错)。
	- model与模型直接交互，这里可以直接传入一个列表或者str等等
	- agent与模型交互，这里必须是字典 -> {"messages": 列表}
	- 三种消息类型的配合
- `/src/structured_output.py`：实现一个故障问题分类器，小的智能体。可以实现输入异常信息，按找pydantic的格式校验，输出，结果如下：![[Pasted image 20261015193211.png]]代码中需要注意的点：因为我们接的是deepseek的模型所有得使用`ToolStrategy(Exception)`，以及关闭deepseek的思考模式`extra_body={"thinking": {"type": "disabled"}})`
	- 在第一周总结的时候，我们加上了try except的机制，防止校验失败。引入了`StructuredOutputValidationError`来处理校验失败的例子
- `/src/tools.py`：借助Codex帮我们写了两组字典模拟数据。工具必须用`@tool`注册，必须在开头写清楚工具描述，方便之后的模型调用。未知服务->字典中没找到if、空参数->if和无故障记录->类比空参数等情况有明确返回值。
- `/src/base_agents_simple.py`：这里其实有两个循环，一个外循环我们来写，一个内循环langchain提供了。外循环是让用户不断输入，Agent不断处理。内循环就是Agent，调用工具的方式。用户输入是`input("请输入")`，遇到回车自动结束输入。
- `/src/stream_example.py`：我们模拟了一次大模型的工具调用，因为此时智能体不止一个更新，所以返回的是一个列表。注意遍历流式输出的时候我们首先判断此时的`chunk["type"]`是不是`updates`，如果是才会遍历的取`chunk["data"].items()`中的step和data，data就是之前我们的response。所以输出这一步的content是`data['messages'][-1].content_blocks}"`![[Pasted image 20261016214919.png]]
- `/src/base_agents.py`：
# Part 2：RAG
- [ ] 知识库能够独立运行
- [ ] 查询可以返回相关证据
- [ ] 且至少有一组可以重复执行的检索评测数据
- [ ] 我们实现的其实就是一个落库，检索的过程，把得到的最相关的证据塞回给上下文操作。
## 理论学习
### Document 和元数据
Langchain实现了一个`Document`类，表示一个文本单元以及关联的元数据：
- `page_content`：表示文本内容
- `metadata`：表示任意元数据的字典
- `id`：文档的字符串标识
Langchain提供了许多不同源的文件加载器，可以轻松加载数据。

### 流程
整体的流程大致如下：
1. 首先我们需要把一份文件进行加载
2. 之后我们对加载进来的文件进行切分处理，可以按固定尺寸的切分，也可以按照章节切分（只适合markdown文件），pdf可以按页结合递归字符来切分，做了一组对比试验。
3. 将切分好的`List[document]`给到Embedding模型，进行向量化的处理。我们需要先加载模型，这里我们用了huggingface上的中文嵌入模型（bge-small-zh）这个模型需要我们明确模型名称，处理的位置(cpu)，缓存存放的位置。之后用Langchain提供的Huggingface嵌入模型的接口来初始化模型。这里已经规定好了维度（模型自己决定的）
	- 什么叫embedding？就是把文字装化成一组向量，向量有维度。它表示的不仅是出现了哪些字，还尝试表达文字的语义
4. 之后把加载好的embedding模型，切分好的chunk，以及文件存放的位置，都传给QdrantVectorStore函数，来进行整个步骤的实现。
	- Qdrant的作用分为两部分，一部分是存储：就是把文字的向量进行存储，保存下元数据等信息。另一部分是检索：按照向量相似度来查询，按照元数据或者ID查询过滤。
	- 向量相似度：其实就是两个向量的距离->有几种方式：余弦相似度，欧几里得距离，点积
5. 最后就是查询步骤。利用Qdrant提供的函数相似度查询，把相似度从高到低排序，得到TOP-K，之后如果有元数据要求进行筛选，然后把返回最相关的证据
6. 最后就是把证据给LLM，让其生成回答。

这里暂时使用的是本地存储，没有使用Qdrant服务或者Docker等。

### 最终环节：检验
我们需要把输出的回答检验一下，我们需要构建一个体系检测这些：
- 检验是否是有依据的回答(是否有证据)
- 证据是否找的准确
为了保证有依据的回答，整体的实现的步骤如下：
1. 利用pydantic的性质规定了LLM的输出的格式：必须满足`AnswerDraft`：规定模型只返回“是否足够、答案、引用了哪些编号”。我们的`answer_question`是作用是校验模型返回的引用编号，并组装三个输出字段，其中会调用`select_evidence`先过滤低分结果，给证据编号为 `E1`、`E2`。之后再调用`build_answer_messages`把证据和约束一起发给LLM，然后模型按结构化输出。
2. 最后RAG的输出又经过一层包装。我们定义了RAG的回答必须是固定格式，一次问答不要只返回一个字符串，而应返回三个独立字段：回答的字符串内容 + 引用(从哪里来的，具体的章节) + 证据(相似度是多少，content是什么)。这三个字段，引用时由程序用 `cited_evidence_ids` 去匹配本次检索到的 `Evidence`，再根据 `source`、`section_path` 和 `page` 组装出来。不是模型生成的避免了假证据的出现。
**证据是否准确？** 我们采用了两个指标：Recall@5 和 RR；分别代表：Top-5命中数与标准来源的比例，RR代表命中的排第几。eg：假设一个标准来源。
- 标准来源排第 1：`Recall@5 = 1`，`RR = 1`。
- 标准来源排第 3：`Recall@5 = 1`，`RR = 1/3`。
- Top-5 没有标准来源：`Recall@5 = 0`，`RR = 0`。
- MRR是个题目的RR的平均值
所以我们编写的`\src\evaluation\retrieval_metrics.py`中编写了几个函数：
- `load_questions`：读取并校验评测集。
- `recall_at_k`：计算单题来源命中比例。
- `first_relevant_rank`：找到首个标准来源的排名。
- `reciprocal_rank`：把排名转换为 `1/rank`。
- `evaluate_questions`：逐题检索并汇总指标。
- `render_markdown_report`：输出可阅读报告。
# Part3：LangGraph
## 理论学习
需要掌握：
- [x] 并行任务
- [x] 流式输出
- [x] 检查点机制 
- [x] 人工干预 
- [ ] 追踪评估支持
![[Pasted image 20261102143803.png]]
LangGraph由两部分组成：一部分是底层的RunTime，另一部分是面向用户的SDK（分为图和函数式，我们一般熟知的式图式的）。对于大语言模型，工具，其他许多的插件由LangChain库来提供。
### 基础知识学习
#### 状态和节点
在定义图的时候，所有节点共享同一个**状态**，状态其实就是一个类，可以是一个类型字典TyoedDict，或者是Pydantic的BaseModel。节点其实就是一个函数，接收此时的状态进行处理，返回的是更新之后的状态。定义好各个组件之后由builder串联起来，之后编译成一幅图。对于完整的图来说，我们需要定义一个初始状态，之后invoke(init_state)，来调用图。可以利用display来显示自己的流程。
#### 边
我们先介绍**静态边**：边只代表控制链，但是不代表数据链，只代表状态的流动。所以对于并行来说，后面的步骤可以看到上一步并行节点的所有数据。下面举个例子：
![[Pasted image 20261102154601.png|133]]  这幅图中当进行到bb时，可以看到b，c，a的全部的数据。
我们这里利用了规约函数，把状态从覆盖，变成了追加。具体的写法就是通过注释类型，第二个参数是`operator.add`。
**条件边**：这里可以把条件边看做一个函数，输入的还是State，输出的是目的节点名称的枚举。之后把条件边用特定的函数加入到builder中就可以。
#### 官网示例学习
1. 定义工具和模型->和前面学的一样，`init_chat_model()`和`@tool`，这里我们把工具列表和model结合起来形成了有根据信息的`model_with_tools`。同时留存了一个字典，工具名称对应工具。
2. 定义状态：LangGraph 中的状态在智能体执行期间持续存在。使用 `operator.add` 的 `Annotated` 类型确保新消息被追加到现有列表中，而不是替换它。
3. 节点的定义
	- 模型节点：节点要返回输入信息之后模型是否有工具调用。
	- 工具节点：执行工具调用。检测messages里面的`tool_calls`
	- 节点接受的都是全局的state。
4. 定义结束的逻辑条件边
	- 就是判断state的message的最后一项中是否有tool_calls
5. 创建一个工作流，就是把边和节点连起来。`agent_builder = StateGraph(MessagesState)`
	- 先添加节点：add_node(名字 + 函数名)；再添加边；最后编译。
	- 整体流程如下：![[Pasted image 20261030161640.png]]![[Pasted image 20261030161640.png]]
6. 之后就是像之前一样调用。
#### 检查点机制（Memory）-> checkPoint
其实整体的思路是：图结构是固定的，切换的只是`thread_id`构造的config，这个是每次invoke的时候传进去的。初始化图的时候，要把checkpointd_db传入，让图构造checkpointer。
为了实现持久化，thread_id区分会话，和重启时可以回复记录，做了以下的修改：
1. 在`incident_graph.py` 中，这个主要提供graph结构化的代码
	- 增加了一个初始节点`begin_turn`这个的作用是初始化这次聊天的消息，就是把上一轮的 `attempts`、工具证据和轨迹一起恢复成初始状态。确保切换的时候不会残留上一轮的消息。
	- 在初始化图的函数中加了一个构造checkpointer的过程
2. 在`demo_use.py`中，增加了可以切换thread和查询状态的部分。
3. 相当于sqlite里面存储了thread_id和对应的消息
#### 人工审批和暂停恢复
其实是在某个节点设置了interrupt这个函数，在使用这个图的时候，这里会停下来，所以在使用的时候需要自己写一个handle_interrupt。在处理完之后其实使用相同的config，加上`Command(resume=resume)`把处理完的结果传回去，再次用一个invoke，此时图会从中断的这个节点的头重新执行。然后节点在接收完毕之后，继续后面的操作。
# Part4：DevPilot 的核心业务功能
## 数据服务
针对这个项目主要有两类数据需要存储，一类是业务数据，一类是知识检索。
- 业务数据：主要是对于在系统运行过程中，各服务的状态；故障发生的时间，位置，解决的办法等；各个服务的日志数据；工单的数据（在Graph中人工批准之后，生成的数据）。
	- PostgreSQL存储：关系型数据库。支持主键索引查询，支持对象查询，支持事务，支持外键，可以按时间、服务名、状态做过滤。
- 知识检索：技术文档经过向量化处理之后存储 + 向量用于相似度计算，payload 用于返回正文、文件名和章节，便于生成答案引用。
	- Qdrant存储：具体可以参考前面的RAG章节，不仅存储，还负责检索
## 工具层
这里的工具都是为了和PostgreSQL交互所以产生的，可以类比成后端中的mapper层，工具的作用见下图：
![[Pasted image 20261112144741.png|700]]
这几个工具把 PostgreSQL 中分散的状态、故障、日志、工单表，以及审批后的写操作，封装成模型可理解、可限制、可测试的受控接口。当前系统优先保证确定性和安全，因此 Graph 直接选择只读工具，模型只在 RAG 答案生成和审批后的工单结果表达中参与。
