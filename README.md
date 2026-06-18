# react
Mana, siz aytgan barcha shartlar va qoidalarga amal qilgan holda tayyorlangan to'liq React ilovasi (App.js). Kod tushunarli bo'lishi uchun komponentlarga ajratilgan va chiroyli zamonaviy CSS dizayni bilan ta'minlangan.

App.js kodi
JavaScript
import React, { useState } from 'react';
import './App.css';

// 1. Counter Komponenti (Controlled)
function Counter({ value, onChange, label }) {
  return (
    <div className="counter-box">
      <span>{label}: <strong>{value}</strong></span>
      <div className="counter-btns">
        <button onClick={() => onChange(value - 1)}>-</button>
        <button onClick={() => onChange(value + 1)}>+</button>
      </div>
    </div>
  );
}

// 2. TodoList Komponenti
function TodoList({ todos, onToggle, onDelete }) {
  if (todos.length === 0) {
    return <p className="empty-state">Hech narsa yo'q 📋</p>;
  }

  return (
    <ul className="todo-list">
      {todos.map((todo) => (
        <li key={todo.id} className={`todo-item ${todo.completed ? 'completed' : ''}`}>
          <span onClick={() => onToggle(todo.id)} className="todo-text">
            {todo.text}
          </span>
          <button onClick={() => onDelete(todo.id)} className="delete-btn">
            &times;
          </button>
        </li>
      ))}
    </ul>
  );
}

// 3. Asosiy App Komponenti (State Lifting shu yerda)
export default function App() {
  // Counter statelari (State Lifting)
  const [counter1, setCounter1] = useState(0);
  const [counter2, setCounter2] = useState(0);
  const [counter3, setCounter3] = useState(0);

  // Todo statelari
  const [todos, setTodos] = useState([]);
  const [inputValue, setInputValue] = useState('');

  // Derived state (Hisoblab chiqariladigan qiymatlar)
  const totalTodos = todos.length;
  const completedTodos = todos.filter(t => t.completed).length;
  const remainingTodos = totalTodos - completedTodos;

  // Todo qo'shish (Enter bosilganda ham ishlaydi)
  const handleAddTodo = (e) => {
    if (e.key === 'Enter' || e.type === 'click') {
      if (inputValue.trim() === '') return;
      
      const newTodo = {
        id: Date.now(), // unikal ID
        text: inputValue,
        completed: false
      };
      
      setTodos([...todos, newTodo]);
      setInputValue('');
    }
  };

  // Todo holatini o'zgartirish (Toggle)
  const handleToggleTodo = (id) => {
    setTodos(
      todos.map(todo => 
        todo.id === id ? { ...todo, completed: !todo.completed } : todo
      )
    );
  };

  // Todo o'chirish
  const handleDeleteTodo = (id) => {
    setTodos(todos.filter(todo => todo.id !== id));
  };

  return (
    <div className="app-container">
      <h1>React Amaliy Mashg'ulot</h1>

      {/* Counterlar bo'limi */}
      <section className="section">
        <h2>1. Counter Komponentlari</h2>
        <div className="counters-wrapper">
          <Counter label="Counter 1" value={counter1} onChange={setCounter1} />
          <Counter label="Counter 2" value={counter2} onChange={setCounter2} />
          <Counter label="Counter 3" value={counter3} onChange={setCounter3} />
        </div>
      </section>

      <hr />

      {/* Todo bo'limi */}
      <section className="section">
        <h2>2. Todo Ro'yxati</h2>
        
        {/* Statisika (Derived State) */}
        <div className="stats-container">
          <div className="stat-card">Jami: {totalTodos}</div>
          <div className="stat-card remaining">Qolgan: {remainingTodos}</div>
          <div className="stat-card completed">Bajarilgan: {completedTodos}</div>
        </div>

        {/* Input input form */}
        <div className="input-group">
          <input 
            type="text" 
            placeholder="Yangi vazifa qo'shing..." 
            value={inputValue}
            onChange={(e) => setInputValue(e.target.value)}
            onKeyDown={handleAddTodo}
          />
          <button onClick={handleAddTodo}>Qo'shish</button>
        </div>

        {/* Todo Ro'yxati yoki Bo'sh holat */}
        <TodoList 
          todos={todos} 
          onToggle={handleToggleTodo} 
          onDelete={handleDeleteTodo} 
        />
      </section>
    </div>
  );
}
App.css kodi (Tashqi stillar)
Ilovaga chiroyli va zamonaviy ko'rinish berish uchun quyidagi kodlarni App.css fayliga joylashtiring:

CSS
body {
  background-color: #f0f2f5;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  color: #333;
  margin: 0;
  padding: 20px;
}

.app-container {
  max-width: 600px;
  margin: 40px auto;
  background: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
}

h1, h2 {
  text-align: center;
  color: #2c3e50;
}

h2 {
  font-size: 1.2rem;
  margin-bottom: 20px;
}

hr {
  border: 0;
  height: 1px;
  background: #eee;
  margin: 30px 0;
}

/* Counter Stillari */
.counters-wrapper {
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

.counter-box {
  flex: 1;
  background: #f8f9fa;
  padding: 15px;
  border-radius: 8px;
  text-align: center;
  border: 1px solid #e9ecef;
}

.counter-btns {
  margin-top: 10px;
  display: flex;
  justify-content: center;
  gap: 8px;
}

.counter-btns button {
  padding: 5px 12px;
  border: none;
  background-color: #007bff;
  color: white;
  border-radius: 4px;
  cursor: pointer;
  font-weight: bold;
}

.counter-btns button:hover {
  background-color: #0056b3;
}

/* Todo Stillari */
.stats-container {
  display: flex;
  justify-content: space-between;
  margin-bottom: 20px;
  gap: 10px;
}

.stat-card {
  flex: 1;
  padding: 10px;
  background: #e3f2fd;
  border-radius: 6px;
  text-align: center;
  font-weight: 600;
  font-size: 0.9rem;
}
.stat-card.remaining { background: #fff3cd; }
.stat-card.completed { background: #d4edda; }

.input-group {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.input-group input {
  flex: 1;
  padding: 10px 15px;
  border: 1px solid #ccc;
  border-radius: 6px;
  font-size: 1rem;
}

.input-group button {
  padding: 10px 20px;
  background: #28a745;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  font-weight: bold;
}

.input-group button:hover {
  background: #218838;
}

.todo-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.todo-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 15px;
  background: #f8f9fa;
  margin-bottom: 8px;
  border-radius: 6px;
  border-left: 4px solid #007bff;
  transition: all 0.2s ease;
}

.todo-text {
  cursor: pointer;
  flex: 1;
}

/* Bajarilgan todo uchun chiziq tortish */
.todo-item.completed {
  border-left-color: #28a745;
  background: #e8f5e9;
}

.todo-item.completed .todo-text {
  text-decoration: line-through;
  color: #888;
}

.delete-btn {
  background: none;
  border: none;
  color: #dc3545;
  font-size: 1.5rem;
  cursor: pointer;
  line-height: 1;
}

.delete-btn:hover {
  color: #bd2130;
}

.empty-state {
  text-align: center;
  color: #888;
  font-style: italic;
  margin-top: 20px;
}
Amaldagi xususiyatlar:
State Lifting: Uchala konter qiymatlari ham App komponenti ichida saqlanadi va pastga boshqariladigan (controlled) ko'rinishda uzatiladi.

Derived State: totalTodos, completedTodos va remainingTodos alohida state-da saqlanmaydi, balki mavjud todos statidan avtomatik hisoblab olinadi.

Empty State: Ro'yxat bo'sh bo'lsa, avtomatik "Hech narsa yo'q 📋" yozuvi chiqadi.

CSS Chiziq: Bajarilgan todo bosilganda .completed .todo-text klassi orqali text-decoration: line-through ishga tushadi.

Enter Key: Input ichida yozib Enter bosilganda ham todo ro'yxatga qo'shiladi (onKeyDown hodisasi orqali).
