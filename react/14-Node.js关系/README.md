# React与Node.js关系详解

## 🎯 学习目标
- 理解React和Node.js的技术栈关系
- 掌握前后端分离开发模式
- 学会全栈JavaScript开发
- 了解部署和集成方案

## 📚 技术栈关系

### 1. 前端与后端分工

#### React (前端)
```javascript
// React组件 - 运行在浏览器中
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    // 调用Node.js后端API
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(data => setUser(data));
  }, [userId]);
  
  return (
    <div>
      <h1>{user?.name}</h1>
      <p>{user?.email}</p>
    </div>
  );
}
```

#### Node.js (后端)
```javascript
// Express服务器 - 运行在服务器上
const express = require('express');
const app = express();

app.get('/api/users/:id', async (req, res) => {
  try {
    const user = await User.findById(req.params.id);
    res.json(user);
  } catch (error) {
    res.status(500).json({ error: '服务器错误' });
  }
});

app.listen(3000, () => {
  console.log('服务器运行在端口3000');
});
```

### 2. 开发环境集成

#### 项目结构
```
my-fullstack-app/
├── client/                 # React前端
│   ├── src/
│   ├── package.json
│   └── public/
├── server/                 # Node.js后端
│   ├── routes/
│   ├── models/
│   ├── package.json
│   └── app.js
├── package.json           # 根目录配置
└── README.md
```

#### 开发脚本配置
```json
// 根目录 package.json
{
  "name": "my-fullstack-app",
  "scripts": {
    "dev": "concurrently \"npm run server\" \"npm run client\"",
    "server": "cd server && npm run dev",
    "client": "cd client && npm start",
    "build": "cd client && npm run build",
    "install-all": "npm install && cd client && npm install && cd ../server && npm install"
  },
  "devDependencies": {
    "concurrently": "^7.0.0"
  }
}
```

### 3. API通信模式

#### RESTful API
```javascript
// React前端 - API调用
const api = {
  // 获取用户列表
  getUsers: async () => {
    const response = await fetch('/api/users');
    return response.json();
  },
  
  // 创建用户
  createUser: async (userData) => {
    const response = await fetch('/api/users', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(userData),
    });
    return response.json();
  },
  
  // 更新用户
  updateUser: async (id, userData) => {
    const response = await fetch(`/api/users/${id}`, {
      method: 'PUT',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify(userData),
    });
    return response.json();
  },
  
  // 删除用户
  deleteUser: async (id) => {
    const response = await fetch(`/api/users/${id}`, {
      method: 'DELETE',
    });
    return response.json();
  }
};
```

#### Node.js后端 - API实现
```javascript
const express = require('express');
const cors = require('cors');
const mongoose = require('mongoose');

const app = express();

// 中间件
app.use(cors());
app.use(express.json());

// 用户模型
const User = mongoose.model('User', {
  name: String,
  email: String,
  age: Number
});

// API路由
app.get('/api/users', async (req, res) => {
  try {
    const users = await User.find();
    res.json(users);
  } catch (error) {
    res.status(500).json({ error: '获取用户列表失败' });
  }
});

app.post('/api/users', async (req, res) => {
  try {
    const user = new User(req.body);
    await user.save();
    res.status(201).json(user);
  } catch (error) {
    res.status(400).json({ error: '创建用户失败' });
  }
});

app.put('/api/users/:id', async (req, res) => {
  try {
    const user = await User.findByIdAndUpdate(
      req.params.id, 
      req.body, 
      { new: true }
    );
    res.json(user);
  } catch (error) {
    res.status(400).json({ error: '更新用户失败' });
  }
});

app.delete('/api/users/:id', async (req, res) => {
  try {
    await User.findByIdAndDelete(req.params.id);
    res.json({ message: '用户删除成功' });
  } catch (error) {
    res.status(400).json({ error: '删除用户失败' });
  }
});
```

### 4. 状态管理集成

#### React前端 - 状态管理
```javascript
// 使用Context API管理全局状态
const AppContext = createContext();

function AppProvider({ children }) {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);
  
  const fetchUsers = async () => {
    setLoading(true);
    try {
      const data = await api.getUsers();
      setUsers(data);
      setError(null);
    } catch (err) {
      setError('获取用户数据失败');
    } finally {
      setLoading(false);
    }
  };
  
  const addUser = async (userData) => {
    try {
      const newUser = await api.createUser(userData);
      setUsers([...users, newUser]);
      return newUser;
    } catch (error) {
      throw new Error('添加用户失败');
    }
  };
  
  const updateUser = async (id, userData) => {
    try {
      const updatedUser = await api.updateUser(id, userData);
      setUsers(users.map(user => 
        user._id === id ? updatedUser : user
      ));
      return updatedUser;
    } catch (error) {
      throw new Error('更新用户失败');
    }
  };
  
  const deleteUser = async (id) => {
    try {
      await api.deleteUser(id);
      setUsers(users.filter(user => user._id !== id));
    } catch (error) {
      throw new Error('删除用户失败');
    }
  };
  
  return (
    <AppContext.Provider value={{
      users,
      loading,
      error,
      fetchUsers,
      addUser,
      updateUser,
      deleteUser
    }}>
      {children}
    </AppContext.Provider>
  );
}
```

### 5. 认证和授权

#### JWT认证实现
```javascript
// Node.js后端 - JWT认证
const jwt = require('jsonwebtoken');
const bcrypt = require('bcryptjs');

// 登录API
app.post('/api/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = await User.findOne({ email });
    
    if (!user || !await bcrypt.compare(password, user.password)) {
      return res.status(401).json({ error: '邮箱或密码错误' });
    }
    
    const token = jwt.sign(
      { userId: user._id, email: user.email },
      process.env.JWT_SECRET,
      { expiresIn: '24h' }
    );
    
    res.json({ token, user: { id: user._id, email: user.email, name: user.name } });
  } catch (error) {
    res.status(500).json({ error: '登录失败' });
  }
});

// 认证中间件
const authenticateToken = (req, res, next) => {
  const authHeader = req.headers['authorization'];
  const token = authHeader && authHeader.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ error: '访问令牌缺失' });
  }
  
  jwt.verify(token, process.env.JWT_SECRET, (err, user) => {
    if (err) {
      return res.status(403).json({ error: '访问令牌无效' });
    }
    req.user = user;
    next();
  });
};

// 受保护的路由
app.get('/api/protected', authenticateToken, (req, res) => {
  res.json({ message: '这是受保护的数据', user: req.user });
});
```

#### React前端 - 认证状态管理
```javascript
// 认证Context
const AuthContext = createContext();

function AuthProvider({ children }) {
  const [user, setUser] = useState(null);
  const [token, setToken] = useState(localStorage.getItem('token'));
  
  const login = async (email, password) => {
    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password }),
      });
      
      const data = await response.json();
      
      if (response.ok) {
        setUser(data.user);
        setToken(data.token);
        localStorage.setItem('token', data.token);
        return data;
      } else {
        throw new Error(data.error);
      }
    } catch (error) {
      throw error;
    }
  };
  
  const logout = () => {
    setUser(null);
    setToken(null);
    localStorage.removeItem('token');
  };
  
  // 自动登录检查
  useEffect(() => {
    if (token) {
      // 验证token有效性
      fetch('/api/auth/verify', {
        headers: { 'Authorization': `Bearer ${token}` }
      })
      .then(res => res.json())
      .then(data => {
        if (data.user) {
          setUser(data.user);
        } else {
          logout();
        }
      })
      .catch(() => logout());
    }
  }, [token]);
  
  return (
    <AuthContext.Provider value={{ user, token, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
}
```

### 6. 部署方案

#### 开发环境
```bash
# 启动开发服务器
npm run dev

# 或者分别启动
npm run server  # 后端服务器 (端口3000)
npm run client  # 前端开发服务器 (端口3001)
```

#### 生产环境部署
```javascript
// Node.js服务器配置
const path = require('path');

// 静态文件服务
app.use(express.static(path.join(__dirname, '../client/build')));

// API路由
app.use('/api', apiRoutes);

// 所有其他请求返回React应用
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, '../client/build/index.html'));
});
```

#### Docker部署
```dockerfile
# Dockerfile
FROM node:16-alpine

WORKDIR /app

# 复制package文件
COPY package*.json ./
COPY client/package*.json ./client/
COPY server/package*.json ./server/

# 安装依赖
RUN npm install
RUN cd client && npm install
RUN cd server && npm install

# 复制源代码
COPY . .

# 构建前端
RUN cd client && npm run build

# 暴露端口
EXPOSE 3000

# 启动命令
CMD ["npm", "start"]
```

### 7. 实时通信

#### WebSocket集成
```javascript
// Node.js后端 - WebSocket
const WebSocket = require('ws');
const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', (ws) => {
  console.log('客户端连接');
  
  ws.on('message', (message) => {
    const data = JSON.parse(message);
    
    // 广播消息给所有客户端
    wss.clients.forEach((client) => {
      if (client.readyState === WebSocket.OPEN) {
        client.send(JSON.stringify(data));
      }
    });
  });
  
  ws.on('close', () => {
    console.log('客户端断开连接');
  });
});
```

#### React前端 - WebSocket
```javascript
// 自定义Hook: WebSocket连接
function useWebSocket(url) {
  const [messages, setMessages] = useState([]);
  const [ws, setWs] = useState(null);
  
  useEffect(() => {
    const websocket = new WebSocket(url);
    
    websocket.onopen = () => {
      console.log('WebSocket连接已建立');
    };
    
    websocket.onmessage = (event) => {
      const message = JSON.parse(event.data);
      setMessages(prev => [...prev, message]);
    };
    
    websocket.onclose = () => {
      console.log('WebSocket连接已关闭');
    };
    
    setWs(websocket);
    
    return () => {
      websocket.close();
    };
  }, [url]);
  
  const sendMessage = (message) => {
    if (ws && ws.readyState === WebSocket.OPEN) {
      ws.send(JSON.stringify(message));
    }
  };
  
  return { messages, sendMessage };
}

// 使用WebSocket的聊天组件
function ChatRoom() {
  const { messages, sendMessage } = useWebSocket('ws://localhost:8080');
  const [inputMessage, setInputMessage] = useState('');
  
  const handleSend = () => {
    if (inputMessage.trim()) {
      sendMessage({
        type: 'message',
        content: inputMessage,
        timestamp: new Date().toISOString()
      });
      setInputMessage('');
    }
  };
  
  return (
    <div>
      <div className="messages">
        {messages.map((msg, index) => (
          <div key={index} className="message">
            <span>{msg.content}</span>
            <small>{new Date(msg.timestamp).toLocaleTimeString()}</small>
          </div>
        ))}
      </div>
      <div className="input-area">
        <input
          value={inputMessage}
          onChange={(e) => setInputMessage(e.target.value)}
          placeholder="输入消息..."
        />
        <button onClick={handleSend}>发送</button>
      </div>
    </div>
  );
}
```

## 🎯 练习题

### 练习1: 创建完整的CRUD应用
创建一个用户管理系统，包含增删改查功能。

### 练习2: 实现JWT认证
创建一个登录系统，使用JWT进行身份验证。

### 练习3: 实时聊天应用
创建一个基于WebSocket的实时聊天应用。

## 📖 相关资源

### 官方文档
- [Express.js官方文档](https://expressjs.com/)
- [MongoDB官方文档](https://docs.mongodb.com/)
- [JWT.io](https://jwt.io/)

### 推荐阅读
- 《Node.js实战》
- 《Express.js指南》
- 《MongoDB权威指南》

## 🎯 学习检查清单

- [ ] 理解前后端分离架构
- [ ] 掌握API通信模式
- [ ] 学会JWT认证
- [ ] 理解WebSocket实时通信
- [ ] 掌握部署方案
- [ ] 完成全栈项目练习

## 🚀 下一步

完成Node.js关系学习后，可以：
- 深入学习特定技术栈（如MERN、MEAN）
- 学习数据库设计
- 掌握云部署方案
- 学习微服务架构 