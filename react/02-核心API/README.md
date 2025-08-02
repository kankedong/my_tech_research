# React核心API

## 🎯 学习目标
- 掌握React Hooks的使用
- 理解组件生命周期
- 学会条件渲染和列表渲染
- 掌握Refs和Context API

## 📚 核心API详解

### 1. React Hooks

#### useState Hook
用于在函数组件中添加状态。

```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  return (
    <div>
      <p>计数: {count}</p>
      <button onClick={() => setCount(count + 1)}>增加</button>
      
      <input 
        value={name} 
        onChange={(e) => setName(e.target.value)} 
        placeholder="输入姓名"
      />
      <p>你好, {name}!</p>
    </div>
  );
}
```

#### useEffect Hook
用于处理副作用，如数据获取、订阅、手动修改DOM等。

```jsx
import React, { useState, useEffect } from 'react';

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);
  
  // 组件挂载时获取用户数据
  useEffect(() => {
    const fetchUser = async () => {
      try {
        const response = await fetch(`/api/users/${userId}`);
        const userData = await response.json();
        setUser(userData);
      } catch (error) {
        console.error('获取用户数据失败:', error);
      } finally {
        setLoading(false);
      }
    };
    
    fetchUser();
  }, [userId]); // 依赖数组，userId变化时重新执行
  
  // 组件卸载时清理订阅
  useEffect(() => {
    const subscription = subscribeToUserUpdates(userId);
    
    return () => {
      subscription.unsubscribe();
    };
  }, [userId]);
  
  if (loading) return <div>加载中...</div>;
  if (!user) return <div>用户不存在</div>;
  
  return (
    <div>
      <h2>{user.name}</h2>
      <p>邮箱: {user.email}</p>
    </div>
  );
}
```

#### useContext Hook
用于在组件树中共享数据，避免props drilling。

```jsx
import React, { createContext, useContext, useState } from 'react';

// 创建Context
const ThemeContext = createContext();
const UserContext = createContext();

// 提供者组件
function App() {
  const [theme, setTheme] = useState('light');
  const [user, setUser] = useState({ name: '张三', role: 'admin' });
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      <UserContext.Provider value={user}>
        <Header />
        <Main />
      </UserContext.Provider>
    </ThemeContext.Provider>
  );
}

// 使用Context的组件
function Header() {
  const { theme, setTheme } = useContext(ThemeContext);
  const user = useContext(UserContext);
  
  return (
    <header className={`header-${theme}`}>
      <h1>欢迎, {user.name}!</h1>
      <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
        切换主题
      </button>
    </header>
  );
}
```

#### useReducer Hook
用于管理复杂的状态逻辑。

```jsx
import React, { useReducer } from 'react';

// 初始状态
const initialState = {
  count: 0,
  step: 1
};

// 动作类型
const ACTIONS = {
  INCREMENT: 'increment',
  DECREMENT: 'decrement',
  SET_STEP: 'set_step',
  RESET: 'reset'
};

// 状态更新函数
function reducer(state, action) {
  switch (action.type) {
    case ACTIONS.INCREMENT:
      return { ...state, count: state.count + state.step };
    case ACTIONS.DECREMENT:
      return { ...state, count: state.count - state.step };
    case ACTIONS.SET_STEP:
      return { ...state, step: action.payload };
    case ACTIONS.RESET:
      return initialState;
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);
  
  return (
    <div>
      <h2>计数器: {state.count}</h2>
      <div>
        <label>
          步长:
          <input
            type="number"
            value={state.step}
            onChange={(e) => dispatch({
              type: ACTIONS.SET_STEP,
              payload: parseInt(e.target.value) || 1
            })}
          />
        </label>
      </div>
      <button onClick={() => dispatch({ type: ACTIONS.INCREMENT })}>
        +
      </button>
      <button onClick={() => dispatch({ type: ACTIONS.DECREMENT })}>
        -
      </button>
      <button onClick={() => dispatch({ type: ACTIONS.RESET })}>
        重置
      </button>
    </div>
  );
}
```

### 2. 条件渲染

#### if语句
```jsx
function Greeting({ isLoggedIn }) {
  if (isLoggedIn) {
    return <h1>欢迎回来!</h1>;
  } else {
    return <h1>请登录</h1>;
  }
}
```

#### 三元运算符
```jsx
function Greeting({ isLoggedIn }) {
  return (
    <div>
      {isLoggedIn ? (
        <h1>欢迎回来!</h1>
      ) : (
        <h1>请登录</h1>
      )}
    </div>
  );
}
```

#### 逻辑与运算符
```jsx
function Mailbox({ unreadMessages }) {
  return (
    <div>
      <h1>Hello!</h1>
      {unreadMessages.length > 0 && (
        <h2>
          您有 {unreadMessages.length} 条未读消息。
        </h2>
      )}
    </div>
  );
}
```

### 3. 列表渲染

#### 使用map方法
```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={todo.id}>
          {todo.text}
        </li>
      ))}
    </ul>
  );
}

// 使用组件
const todos = [
  { id: 1, text: '学习React' },
  { id: 2, text: '写代码' },
  { id: 3, text: '睡觉' }
];

<TodoList todos={todos} />
```

#### 列表和Key
```jsx
function ProductList({ products }) {
  return (
    <div className="product-grid">
      {products.map(product => (
        <div key={product.id} className="product-card">
          <img src={product.image} alt={product.name} />
          <h3>{product.name}</h3>
          <p>价格: ¥{product.price}</p>
          <button>添加到购物车</button>
        </div>
      ))}
    </div>
  );
}
```

### 4. Refs

#### useRef Hook
```jsx
import React, { useRef, useEffect } from 'react';

function TextInputWithFocusButton() {
  const inputRef = useRef(null);
  
  const focusInput = () => {
    inputRef.current.focus();
  };
  
  useEffect(() => {
    // 组件挂载时自动聚焦
    inputRef.current.focus();
  }, []);
  
  return (
    <div>
      <input ref={inputRef} type="text" />
      <button onClick={focusInput}>聚焦输入框</button>
    </div>
  );
}
```

#### 测量DOM元素
```jsx
function MeasureExample() {
  const [height, setHeight] = useState(0);
  const measuredRef = useRef(null);
  
  useEffect(() => {
    if (measuredRef.current) {
      setHeight(measuredRef.current.getBoundingClientRect().height);
    }
  });
  
  return (
    <div>
      <h1 ref={measuredRef}>Hello, world</h1>
      <h2>上面的标题高度是 {Math.round(height)}px</h2>
    </div>
  );
}
```

### 5. 自定义Hooks

#### 创建自定义Hook
```jsx
import { useState, useEffect } from 'react';

// 自定义Hook: 获取窗口大小
function useWindowSize() {
  const [windowSize, setWindowSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });
  
  useEffect(() => {
    const handleResize = () => {
      setWindowSize({
        width: window.innerWidth,
        height: window.innerHeight,
      });
    };
    
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
  
  return windowSize;
}

// 使用自定义Hook
function ResponsiveComponent() {
  const { width, height } = useWindowSize();
  
  return (
    <div>
      <p>窗口宽度: {width}px</p>
      <p>窗口高度: {height}px</p>
    </div>
  );
}
```

#### 数据获取Hook
```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await fetch(url);
        if (!response.ok) {
          throw new Error('网络请求失败');
        }
        const result = await response.json();
        setData(result);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };
    
    fetchData();
  }, [url]);
  
  return { data, loading, error };
}

// 使用Hook
function UserList() {
  const { data: users, loading, error } = useFetch('/api/users');
  
  if (loading) return <div>加载中...</div>;
  if (error) return <div>错误: {error}</div>;
  
  return (
    <ul>
      {users?.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

## 🎯 练习题

### 练习1: 购物车组件
创建一个购物车组件，使用useState管理商品列表。

```jsx
function ShoppingCart() {
  const [items, setItems] = useState([]);
  const [newItem, setNewItem] = useState('');
  
  const addItem = () => {
    if (newItem.trim()) {
      setItems([...items, { id: Date.now(), name: newItem, quantity: 1 }]);
      setNewItem('');
    }
  };
  
  const removeItem = (id) => {
    setItems(items.filter(item => item.id !== id));
  };
  
  const updateQuantity = (id, newQuantity) => {
    setItems(items.map(item => 
      item.id === id ? { ...item, quantity: newQuantity } : item
    ));
  };
  
  return (
    <div>
      <h2>购物车</h2>
      <div>
        <input
          value={newItem}
          onChange={(e) => setNewItem(e.target.value)}
          placeholder="添加商品"
        />
        <button onClick={addItem}>添加</button>
      </div>
      <ul>
        {items.map(item => (
          <li key={item.id}>
            {item.name} - 数量: {item.quantity}
            <button onClick={() => updateQuantity(item.id, item.quantity + 1)}>
              +
            </button>
            <button onClick={() => updateQuantity(item.id, Math.max(0, item.quantity - 1))}>
              -
            </button>
            <button onClick={() => removeItem(item.id)}>删除</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### 练习2: 主题切换器
创建一个主题切换器，使用useContext管理主题状态。

```jsx
// 你的代码
const ThemeContext = createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

function ThemeToggle() {
  const { theme, setTheme } = useContext(ThemeContext);
  
  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      当前主题: {theme}
    </button>
  );
}

function App() {
  return (
    <ThemeProvider>
      <div className={`app-${theme}`}>
        <ThemeToggle />
        <h1>主题切换示例</h1>
      </div>
    </ThemeProvider>
  );
}
```

## 📖 相关资源

### 官方文档
- [React Hooks官方文档](https://react.dev/reference/react)
- [useState Hook](https://react.dev/reference/react/useState)
- [useEffect Hook](https://react.dev/reference/react/useEffect)

### 推荐阅读
- 《React学习手册》第4-6章
- 《深入React技术栈》第2-3章

## 🎯 学习检查清单

- [ ] 掌握useState Hook
- [ ] 理解useEffect Hook
- [ ] 学会使用useContext
- [ ] 掌握useReducer
- [ ] 理解条件渲染
- [ ] 掌握列表渲染和key
- [ ] 学会使用useRef
- [ ] 能够创建自定义Hooks
- [ ] 完成练习题

## 🚀 下一步

完成核心API学习后，继续学习：
- [03-状态管理](./../03-状态管理/README.md) - 状态管理方案 