## 虚拟环境和配置
我们需要一个学习这部分的专属目录，以及虚拟的环境，建议每学习新的一部分/ 开始一个新项目，都创建一个新文件夹，用一个全新的虚拟环境，避免版本冲突：
1. 在我们希望的位置创建一个文件夹，名字随意。`D:\AI\Agent` -> `my_fastapi_project`
2. 用vscode打开文件夹
3. 新建一个`requirement.txt`，代表其中是我们需要的依赖 在文件中输入下面的依赖项
```
fastapi
redis
types-redis
uvicorn
```
4. 在上方的输入框中输入`>Create Environment`
![[Pasted image 20260929174420.png]]
5. 点击创建venv虚拟环境，选择我们刚刚的依赖文件，开始自动创建。
## demo 结构和初始化
对于一些大型的项目，建议的结构如下：
```
my_fastapi_project/
├── app/
│   ├── __init__.py
│   ├── main.py         # 应用入口
│   ├── api/            # API路由
│   │   ├── __init__.py
│   │   ├── items.py
│   │   └── users.py
│   ├── models/         # 数据模型
│   │   ├── __init__.py
│   │   └── user.py
│   ├── schemas/        # Pydantic模型
│   │   ├── __init__.py
│   │   └── user.py
│   └── db/             # 数据库相关
│       ├── __init__.py
│       └── session.py
├── tests/              # 测试代码
│   ├── __init__.py
│   └── test_api.py
├── requirements.txt    # 依赖列表
└── .env                # 环境变量
```
我们这里先写一个简单的`main.py`文件，来实现一个简单的demo，来示范一下`fastapi`的流程
```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def root():
    return {"message": "Hello World"}
```
我们按F5，然后选择FastAPI，来开始调试，成功之后下面的界面：
![[Pasted image 20260929175015.png]]
其实运行的命令是：`uvicorn main:app --reload`  main是文件名，app是其中的实例名。
- 打开浏览器访问 `http://127.0.0.1:8000`
- 交互式文档：`http://127.0.0.1:8000/docs` 这里其实是自动搭载了swagger
- 替代文档：`http://127.0.0.1:8000/redoc`
## 调试与测试
调试步骤，在 VS Code 中：
1. 设置断点
2. 按 F5 启动调试
3. 在浏览器中访问 API 端点
单元测试步骤，下面有实例代码：
```python
# test_main.py
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_read_root():
    response = client.get("/")
    assert response.status_code == 200
    assert response.json() == {"message": "Hello, FastAPI!"}
```
## 部署
### Docker 部署
创建 `Dockerfile`：
```
FROM python:3.9

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "80"]
```

构建并运行：
```
docker build -t fastapi-app .
docker run -d -p 80:80 fastapi-app
```

## 框架对比
![[Pasted image 20261009164329.png]]