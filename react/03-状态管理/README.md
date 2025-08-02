# React状态管理

## 🎯 学习目标
- 理解状态管理的重要性
- 掌握useState和useReducer的使用
- 学会Context API进行全局状态管理
- 了解Redux和Zustand等第三方状态管理库
- 掌握状态管理的最佳实践

## 📚 状态管理方案

### 1. 本地状态管理

#### useState Hook
适用于简单的组件状态管理。

```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('');
  
  const increment = () => setCount(count + 1);
  const decrement = () => setCount(count - 1);
  const reset = () => setCount(0);
  
  return (
    <div>
      <h2>计数器: {count}</h2>
      <input
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="输入姓名"
      />
      <p>你好, {name}!</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>重置</button>
    </div>
  );
}
```

#### useReducer Hook
适用于复杂的状态逻辑管理。

```jsx
import React, { useReducer } from 'react';

// 初始状态
const initialState = {
  todos: [],
  filter: 'all',
  loading: false
};

// 动作类型
const ACTIONS = {
  ADD_TODO: 'add_todo',
  TOGGLE_TODO: 'toggle_todo',
  DELETE_TODO: 'delete_todo',
  SET_FILTER: 'set_filter',
  SET_LOADING: 'set_loading'
};

// 状态更新函数
function todoReducer(state, action) {
  switch (action.type) {
    case ACTIONS.ADD_TODO:
      return {
        ...state,
        todos: [...state.todos, {
          id: Date.now(),
          text: action.payload,
          completed: false
        }]
      };
      
    case ACTIONS.TOGGLE_TODO:
      return {
        ...state,
        todos: state.todos.map(todo =>
          todo.id === action.payload
            ? { ...todo, completed: !todo.completed }
            : todo
        )
      };
      
    case ACTIONS.DELETE_TODO:
      return {
        ...state,
        todos: state.todos.filter(todo => todo.id !== action.payload)
      };
      
    case ACTIONS.SET_FILTER:
      return {
        ...state,
        filter: action.payload
      };
      
    case ACTIONS.SET_LOADING:
      return {
        ...state,
        loading: action.payload
      };
      
    default:
      return state;
  }
}

function TodoApp() {
  const [state, dispatch] = useReducer(todoReducer, initialState);
  const [newTodo, setNewTodo] = useState('');
  
  const addTodo = () => {
    if (newTodo.trim()) {
      dispatch({ type: ACTIONS.ADD_TODO, payload: newTodo });
      setNewTodo('');
    }
  };
  
  const toggleTodo = (id) => {
    dispatch({ type: ACTIONS.TOGGLE_TODO, payload: id });
  };
  
  const deleteTodo = (id) => {
    dispatch({ type: ACTIONS.DELETE_TODO, payload: id });
  };
  
  const setFilter = (filter) => {
    dispatch({ type: ACTIONS.SET_FILTER, payload: filter });
  };
  
  // 过滤待办事项
  const filteredTodos = state.todos.filter(todo => {
    if (state.filter === 'active') return !todo.completed;
    if (state.filter === 'completed') return todo.completed;
    return true;
  });
  
  return (
    <div>
      <h1>待办事项</h1>
      
      <div>
        <input
          value={newTodo}
          onChange={(e) => setNewTodo(e.target.value)}
          placeholder="添加新待办事项"
        />
        <button onClick={addTodo}>添加</button>
      </div>
      
      <div>
        <button onClick={() => setFilter('all')}>全部</button>
        <button onClick={() => setFilter('active')}>进行中</button>
        <button onClick={() => setFilter('completed')}>已完成</button>
      </div>
      
      <ul>
        {filteredTodos.map(todo => (
          <li key={todo.id}>
            <input
              type="checkbox"
              checked={todo.completed}
              onChange={() => toggleTodo(todo.id)}
            />
            <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
              {todo.text}
            </span>
            <button onClick={() => deleteTodo(todo.id)}>删除</button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### 2. Context API

#### 创建Context
```jsx
import React, { createContext, useContext, useState } from 'react';

// 创建Context
const AppContext = createContext();

// 提供者组件
function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [theme, setTheme] = useState('light');
  const [notifications, setNotifications] = useState([]);
  
  const login = (userData) => {
    setUser(userData);
  };
  
  const logout = () => {
    setUser(null);
  };
  
  const toggleTheme = () => {
    setTheme(theme === 'light' ? 'dark' : 'light');
  };
  
  const addNotification = (message) => {
    const notification = {
      id: Date.now(),
      message,
      timestamp: new Date().toISOString()
    };
    setNotifications(prev => [...prev, notification]);
  };
  
  const removeNotification = (id) => {
    setNotifications(prev => prev.filter(n => n.id !== id));
  };
  
  const contextValue = {
    user,
    theme,
    notifications,
    login,
    logout,
    toggleTheme,
    addNotification,
    removeNotification
  };
  
  return (
    <AppContext.Provider value={contextValue}>
      {children}
    </AppContext.Provider>
  );
}

// 自定义Hook
function useAppContext() {
  const context = useContext(AppContext);
  if (!context) {
    throw new Error('useAppContext必须在AppProvider内部使用');
  }
  return context;
}
```

#### 使用Context的组件
```jsx
function Header() {
  const { user, theme, toggleTheme } = useAppContext();
  
  return (
    <header className={`header-${theme}`}>
      <h1>我的应用</h1>
      {user ? (
        <div>
          <span>欢迎, {user.name}!</span>
          <button onClick={logout}>退出</button>
        </div>
      ) : (
        <button>登录</button>
      )}
      <button onClick={toggleTheme}>
        切换主题 ({theme})
      </button>
    </header>
  );
}

function NotificationPanel() {
  const { notifications, removeNotification } = useAppContext();
  
  return (
    <div className="notifications">
      {notifications.map(notification => (
        <div key={notification.id} className="notification">
          <span>{notification.message}</span>
          <button onClick={() => removeNotification(notification.id)}>
            ×
          </button>
        </div>
      ))}
    </div>
  );
}

function App() {
  return (
    <AppProvider>
      <div className="app">
        <Header />
        <NotificationPanel />
        <Main />
      </div>
    </AppProvider>
  );
}
```

### 3. Redux Toolkit

#### 安装和配置
```bash
npm install @reduxjs/toolkit react-redux
```

#### 创建Store
```jsx
import { configureStore, createSlice } from '@reduxjs/toolkit';

// 用户Slice
const userSlice = createSlice({
  name: 'user',
  initialState: {
    currentUser: null,
    loading: false,
    error: null
  },
  reducers: {
    setUser: (state, action) => {
      state.currentUser = action.payload;
    },
    setLoading: (state, action) => {
      state.loading = action.payload;
    },
    setError: (state, action) => {
      state.error = action.payload;
    },
    logout: (state) => {
      state.currentUser = null;
      state.error = null;
    }
  }
});

// 购物车Slice
const cartSlice = createSlice({
  name: 'cart',
  initialState: {
    items: [],
    total: 0
  },
  reducers: {
    addItem: (state, action) => {
      const existingItem = state.items.find(item => item.id === action.payload.id);
      if (existingItem) {
        existingItem.quantity += 1;
      } else {
        state.items.push({ ...action.payload, quantity: 1 });
      }
      state.total = state.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
    },
    removeItem: (state, action) => {
      state.items = state.items.filter(item => item.id !== action.payload);
      state.total = state.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
    },
    updateQuantity: (state, action) => {
      const { id, quantity } = action.payload;
      const item = state.items.find(item => item.id === id);
      if (item) {
        item.quantity = quantity;
        state.total = state.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
      }
    },
    clearCart: (state) => {
      state.items = [];
      state.total = 0;
    }
  }
});

// 配置Store
const store = configureStore({
  reducer: {
    user: userSlice.reducer,
    cart: cartSlice.reducer
  }
});

export const { setUser, setLoading, setError, logout } = userSlice.actions;
export const { addItem, removeItem, updateQuantity, clearCart } = cartSlice.actions;
export default store;
```

#### 在React中使用Redux
```jsx
import React from 'react';
import { Provider, useSelector, useDispatch } from 'react-redux';
import store, { addItem, removeItem, updateQuantity } from './store';

function ProductList() {
  const dispatch = useDispatch();
  const cartItems = useSelector(state => state.cart.items);
  
  const products = [
    { id: 1, name: '商品1', price: 100 },
    { id: 2, name: '商品2', price: 200 },
    { id: 3, name: '商品3', price: 300 }
  ];
  
  const handleAddToCart = (product) => {
    dispatch(addItem(product));
  };
  
  return (
    <div>
      <h2>商品列表</h2>
      {products.map(product => (
        <div key={product.id}>
          <h3>{product.name}</h3>
          <p>价格: ¥{product.price}</p>
          <button onClick={() => handleAddToCart(product)}>
            添加到购物车
          </button>
        </div>
      ))}
    </div>
  );
}

function ShoppingCart() {
  const dispatch = useDispatch();
  const { items, total } = useSelector(state => state.cart);
  
  const handleRemoveItem = (id) => {
    dispatch(removeItem(id));
  };
  
  const handleUpdateQuantity = (id, quantity) => {
    dispatch(updateQuantity({ id, quantity }));
  };
  
  return (
    <div>
      <h2>购物车</h2>
      {items.length === 0 ? (
        <p>购物车为空</p>
      ) : (
        <>
          {items.map(item => (
            <div key={item.id}>
              <span>{item.name}</span>
              <span>数量: {item.quantity}</span>
              <span>价格: ¥{item.price * item.quantity}</span>
              <button onClick={() => handleUpdateQuantity(item.id, item.quantity + 1)}>
                +
              </button>
              <button onClick={() => handleUpdateQuantity(item.id, Math.max(0, item.quantity - 1))}>
                -
              </button>
              <button onClick={() => handleRemoveItem(item.id)}>
                删除
              </button>
            </div>
          ))}
          <div>
            <strong>总计: ¥{total}</strong>
          </div>
        </>
      )}
    </div>
  );
}

function App() {
  return (
    <Provider store={store}>
      <div className="app">
        <ProductList />
        <ShoppingCart />
      </div>
    </Provider>
  );
}
```

### 4. Zustand

#### 安装
```bash
npm install zustand
```

#### 创建Store
```jsx
import { create } from 'zustand';

// 用户Store
const useUserStore = create((set) => ({
  user: null,
  loading: false,
  error: null,
  
  login: async (email, password) => {
    set({ loading: true, error: null });
    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ email, password })
      });
      
      const data = await response.json();
      
      if (response.ok) {
        set({ user: data.user, loading: false });
        localStorage.setItem('token', data.token);
      } else {
        set({ error: data.error, loading: false });
      }
    } catch (error) {
      set({ error: '登录失败', loading: false });
    }
  },
  
  logout: () => {
    set({ user: null, error: null });
    localStorage.removeItem('token');
  },
  
  setUser: (user) => set({ user }),
  setError: (error) => set({ error }),
  setLoading: (loading) => set({ loading })
}));

// 购物车Store
const useCartStore = create((set, get) => ({
  items: [],
  
  addItem: (product) => {
    const { items } = get();
    const existingItem = items.find(item => item.id === product.id);
    
    if (existingItem) {
      set({
        items: items.map(item =>
          item.id === product.id
            ? { ...item, quantity: item.quantity + 1 }
            : item
        )
      });
    } else {
      set({
        items: [...items, { ...product, quantity: 1 }]
      });
    }
  },
  
  removeItem: (id) => {
    const { items } = get();
    set({
      items: items.filter(item => item.id !== id)
    });
  },
  
  updateQuantity: (id, quantity) => {
    const { items } = get();
    set({
      items: items.map(item =>
        item.id === id ? { ...item, quantity } : item
      )
    });
  },
  
  clearCart: () => set({ items: [] }),
  
  getTotal: () => {
    const { items } = get();
    return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
  }
}));
```

#### 在组件中使用
```jsx
function LoginForm() {
  const { login, loading, error } = useUserStore();
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    await login(email, password);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="邮箱"
        required
      />
      <input
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="密码"
        required
      />
      <button type="submit" disabled={loading}>
        {loading ? '登录中...' : '登录'}
      </button>
      {error && <p className="error">{error}</p>}
    </form>
  );
}

function ProductCard({ product }) {
  const addItem = useCartStore(state => state.addItem);
  
  return (
    <div className="product-card">
      <h3>{product.name}</h3>
      <p>价格: ¥{product.price}</p>
      <button onClick={() => addItem(product)}>
        添加到购物车
      </button>
    </div>
  );
}

function CartSummary() {
  const items = useCartStore(state => state.items);
  const getTotal = useCartStore(state => state.getTotal);
  
  return (
    <div className="cart-summary">
      <h3>购物车 ({items.length} 件商品)</h3>
      <p>总计: ¥{getTotal()}</p>
    </div>
  );
}
```

## 🎯 练习题

### 练习1: 待办事项应用
使用useReducer创建一个完整的待办事项应用。

### 练习2: 主题切换器
使用Context API创建一个主题切换器。

### 练习3: 购物车应用
使用Redux Toolkit创建一个购物车应用。

## 📖 相关资源

### 官方文档
- [React Context API](https://react.dev/reference/react/createContext)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [Zustand](https://zustand-demo.pmnd.rs/)

### 推荐阅读
- 《React状态管理实战》
- 《Redux实战》

## 🎯 学习检查清单

- [ ] 掌握useState和useReducer
- [ ] 理解Context API的使用
- [ ] 学会Redux Toolkit
- [ ] 了解Zustand
- [ ] 掌握状态管理最佳实践
- [ ] 完成练习题

## 🚀 下一步

完成状态管理学习后，继续学习：
- [04-路由管理](./../04-路由管理/README.md) - 路由和导航 