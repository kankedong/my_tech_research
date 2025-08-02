# React基础概念

## 🎯 学习目标
- 理解React的核心思想
- 掌握组件化开发
- 理解JSX语法
- 了解虚拟DOM机制
- 掌握单向数据流

## 📚 核心概念

### 1. 组件化思想

#### 什么是组件？
组件是React应用的基本构建块，是UI的独立、可重用的部分。

```jsx
// 函数组件
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// 类组件
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```

#### 组件的特点
- **可重用性**: 一次定义，多处使用
- **独立性**: 组件之间相互独立
- **组合性**: 组件可以组合成更复杂的组件
- **可维护性**: 每个组件职责单一

### 2. JSX语法

#### JSX是什么？
JSX是JavaScript XML的缩写，允许在JavaScript中写HTML。

```jsx
// JSX语法
const element = (
  <div className="container">
    <h1>Hello World</h1>
    <p>这是一个段落</p>
  </div>
);

// 编译后的JavaScript
const element = React.createElement(
  'div',
  { className: 'container' },
  React.createElement('h1', null, 'Hello World'),
  React.createElement('p', null, '这是一个段落')
);
```

#### JSX规则
- 必须有一个根元素
- 标签必须闭合
- 使用camelCase命名属性
- 使用大括号插入JavaScript表达式

```jsx
// 正确的JSX
const element = (
  <div>
    <h1>标题</h1>
    <p>内容</p>
  </div>
);

// 使用JavaScript表达式
const name = 'React';
const element = <h1>Hello, {name}</h1>;

// 条件渲染
const isLoggedIn = true;
const element = (
  <div>
    {isLoggedIn ? <h1>欢迎回来!</h1> : <h1>请登录</h1>}
  </div>
);
```

### 3. 虚拟DOM

#### 什么是虚拟DOM？
虚拟DOM是React的核心概念，是真实DOM的JavaScript对象表示。

```jsx
// 虚拟DOM结构
const virtualDOM = {
  type: 'div',
  props: {
    className: 'container',
    children: [
      {
        type: 'h1',
        props: {
          children: 'Hello World'
        }
      }
    ]
  }
};
```

#### 虚拟DOM的优势
- **性能优化**: 批量更新，减少DOM操作
- **跨平台**: 可以渲染到不同平台
- **易于测试**: 可以独立测试虚拟DOM

### 4. 单向数据流

#### 数据流向
React中的数据流是单向的，从父组件流向子组件。

```jsx
// 父组件
function Parent() {
  const [data, setData] = useState('Hello');
  
  return (
    <div>
      <Child message={data} />
      <button onClick={() => setData('Updated')}>
        更新数据
      </button>
    </div>
  );
}

// 子组件
function Child({ message }) {
  return <p>{message}</p>;
}
```

#### 数据流特点
- **向下传递**: 数据从父组件传递给子组件
- **向上回调**: 子组件通过回调函数向父组件传递数据
- **不可变性**: 数据不应该直接修改

### 5. Props和State

#### Props（属性）
Props是从父组件传递给子组件的数据。

```jsx
// 父组件传递props
function Parent() {
  return <Child name="React" age={5} />;
}

// 子组件接收props
function Child(props) {
  return (
    <div>
      <p>姓名: {props.name}</p>
      <p>年龄: {props.age}</p>
    </div>
  );
}

// 使用解构赋值
function Child({ name, age }) {
  return (
    <div>
      <p>姓名: {name}</p>
      <p>年龄: {age}</p>
    </div>
  );
}
```

#### State（状态）
State是组件内部的私有数据。

```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>计数: {count}</p>
      <button onClick={() => setCount(count + 1)}>
        增加
      </button>
      <button onClick={() => setCount(count - 1)}>
        减少
      </button>
    </div>
  );
}
```

### 6. 事件处理

#### 事件绑定
React中的事件处理使用驼峰命名法。

```jsx
function Button() {
  const handleClick = () => {
    alert('按钮被点击了!');
  };
  
  return <button onClick={handleClick}>点击我</button>;
}
```

#### 事件对象
```jsx
function Form() {
  const handleSubmit = (event) => {
    event.preventDefault(); // 阻止默认行为
    console.log('表单提交');
  };
  
  const handleChange = (event) => {
    console.log('输入值:', event.target.value);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} />
      <button type="submit">提交</button>
    </form>
  );
}
```

## 🎯 练习题

### 练习1: 创建简单组件
创建一个显示用户信息的组件。

```jsx
// 你的代码
function UserInfo({ name, email, age }) {
  return (
    <div className="user-info">
      <h2>用户信息</h2>
      <p>姓名: {name}</p>
      <p>邮箱: {email}</p>
      <p>年龄: {age}</p>
    </div>
  );
}

// 使用组件
<UserInfo name="张三" email="zhangsan@example.com" age={25} />
```

### 练习2: 状态管理
创建一个计数器组件，包含增加、减少和重置功能。

```jsx
// 你的代码
function Counter() {
  const [count, setCount] = useState(0);
  
  const increment = () => setCount(count + 1);
  const decrement = () => setCount(count - 1);
  const reset = () => setCount(0);
  
  return (
    <div className="counter">
      <h2>计数器</h2>
      <p>当前值: {count}</p>
      <button onClick={increment}>+</button>
      <button onClick={decrement}>-</button>
      <button onClick={reset}>重置</button>
    </div>
  );
}
```

## 📖 相关资源

### 官方文档
- [React官方文档 - 基础概念](https://react.dev/learn)
- [JSX介绍](https://react.dev/learn/writing-markup-with-jsx)

### 推荐阅读
- 《React学习手册》第1-3章
- 《深入React技术栈》第1章

### 在线练习
- [CodeSandbox React模板](https://codesandbox.io/s/new)
- [React官方教程](https://react.dev/learn/tutorial-tic-tac-toe)

## 🎯 学习检查清单

- [ ] 理解组件化思想
- [ ] 掌握JSX语法规则
- [ ] 了解虚拟DOM概念
- [ ] 理解单向数据流
- [ ] 掌握Props和State的区别
- [ ] 学会事件处理
- [ ] 完成练习题

## 🚀 下一步

完成基础概念学习后，继续学习：
- [02-核心API](./../02-核心API/README.md) - React核心API和Hooks 