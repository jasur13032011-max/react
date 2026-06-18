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
Mana, siz aytgan barcha shartlar (kamida 10 ta mahsulot, filtrlar, switch pattern, early return va chiroyli dizayn) asosida tayyorlangan to'liq React ilovasi (ProductApp.js).

ProductApp.js kodi
JavaScript
import React, { useState, useEffect } from 'react';
import './ProductApp.css';

// 1. Boshlang'ich mahsulotlar ro'yxati (Kamida 10 ta)
const INITIAL_PRODUCTS = [
  { id: 'p1', name: 'iPhone 15 Pro', price: 1200, category: 'Elektronika', available: true },
  { id: 'p2', name: 'MacBook Air M3', price: 1500, category: 'Elektronika', available: true },
  { id: 'p3', name: 'Nike Air Max', price: 150, category: 'Kiyim', available: true },
  { id: 'p4', name: 'Zara kurtka', price: 80, category: 'Kiyim', available: false }, // mavjud emas
  { id: 'p5', name: 'Shovqin so'ndiruvchi quloqchin', price: 300, category: 'Elektronika', available: true },
  { id: 'p6', name: 'Smart divan', price: 900, category: 'Mebel', available: true },
  { id: 'p7', name: 'Oshxona stoli', price: 250, category: 'Mebel', available: false }, // mavjud emas
  { id: 'p8', name: 'Harry Potter (To'plam)', price: 45, category: 'Kitoblar', available: true },
  { id: 'p9', name: 'Javascript qo'llanma', price: 25, category: 'Kitoblar', available: true },
  { id: 'p10', name: 'Ergonomik kreslo', price: 350, category: 'Mebel', available: true },
];

export default function ProductApp() {
  // State'lar
  const [products, setProducts] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // Filtrlar uchun state'lar
  const [selectedCategory, setSelectedCategory] = useState('All');
  const [maxPrice, setMaxPrice] = useState(2000);
  
  // UI ko'rinish formati: 'grid' yoki 'list' (Switch pattern uchun)
  const [viewMode, setViewMode] = useState('grid'); 

  // Ma'lumotlarni simulyatsiya qilish (Loading va Error holatlarini ko'rsatish uchun)
  useEffect(() => {
    const timer = setTimeout(() => {
      try {
        // Agar xatolikni sinab ko'rmoqchi bo'lsangiz, quyidagi qatorni oching:
        // throw new Error("Ma'lumotlarni yuklashda xatolik yuz berdi!");
        setProducts(INITIAL_PRODUCTS);
        setLoading(false);
      } catch (err) {
        setError(err.message);
        setLoading(false);
      }
    }, 1000); // 1 soniya kutish

    return () => clearTimeout(timer);
  }, []);

  // --- Early Return Pattern (Loading, Error va Data uchun) ---
  if (loading) {
    return <div className="status-container loading">⏳ Ma'lumotlar yuklanmoqda...</div>;
  }

  if (error) {
    return <div className="status-container error">❌ Xatolik: {error}</div>;
  }

  // Filtrlash jarayoni
  const filteredProducts = products.filter(product => {
    const matchesCategory = selectedCategory === 'All' || product.category === selectedCategory;
    const matchesPrice = product.price <= maxPrice;
    return matchesCategory && matchesPrice;
  });

  // Kategoriyalar ro'yxatini dinamik olish
  const categories = ['All', ...new Set(products.map(p => p.category))];

  return (
    <div className="catalog-container">
      <h1>Mahsulotlar Katalogi</h1>

      {/* Filtrlar paneli */}
      <div className="filters-section">
        {/* Kategoriya Dropdown filtri */}
        <div className="filter-group">
          <label htmlFor="category-select">Kategoriya:</label>
          <select 
            id="category-select"
            value={selectedCategory} 
            onChange={(e) => setSelectedCategory(e.target.value)}
          >
            {categories.map(cat => (
              <key id={cat} value={cat}>{cat}</key> /* Kalit so'z sifatida kategoriya nomi */
              <option key={cat} value={cat}>{cat}</option>
            ))}
          </select>
        </div>

        {/* Narx oraliq Slider filtri */}
        <div className="filter-group">
          <label>Maksimal narx: <strong>${maxPrice}</strong></label>
          <input 
            type="range" 
            min="0" 
            max="2000" 
            step="50"
            value={maxPrice} 
            onChange={(e) => setMaxPrice(Number(e.target.value))}
          />
        </div>

        {/* UI rejimini almashtirish (Switch uchun) */}
        <div className="filter-group view-toggle">
          <label>Ko'rinish:</label>
          <button 
            className={viewMode === 'grid' ? 'active' : ''} 
            onClick={() => setViewMode('grid')}
          >
            Grid
          </button>
          <button 
            className={viewMode === 'list' ? 'active' : ''} 
            onClick={() => setViewMode('list')}
          >
            List
          </button>
        </div>
      </div>

      <hr />

      {/* --- Conditional Rendering: Bo'sh holat tekshiruvi --- */}
      {filteredProducts.length === 0 ? (
        <div className="empty-state">🔍 Topilmadi</div>
      ) : (
        /* --- Switch Pattern orqali UI variantini tanlash --- */
        (() => {
          switch (viewMode) {
            case 'list':
              return (
                <div className="products-list-view">
                  {filteredProducts.map(product => (
                    <div 
                      key={product.id} // Har doim unikal ID, index emas!
                      className={`product-list-item ${!product.available ? 'not-available' : ''}`}
                    >
                      <span className="p-name">{product.name}</span>
                      <span className="p-cat">{product.category}</span>
                      <span className="p-price">${product.price}</span>
                      {!product.available && <span className="badge">Mavjud emas</span>}
                    </div>
                  ))}
                </div>
              );
            case 'grid':
            default:
              return (
                <div className="products-grid-view">
                  {filteredProducts.map(product => (
                    <div 
                      key={product.id} // Har doim unikal ID, index emas!
                      className={`product-card ${!product.available ? 'not-available' : ''}`}
                    >
                      <h3>{product.name}</h3>
                      <p className="category">{product.category}</p>
                      <p className="price">${product.price}</p>
                      {!product.available && <div className="status-tag">🚫 Mavjud emas</div>}
                    </div>
                  ))}
                </div>
              );
          }
        })()
      )}
    </div>
  );
}
ProductApp.css kodi
Ushbu CSS fayli orqali mahsulotlar mavjud bo'lmaganda xiralashish (opacity: 0.4), chiroyli grid/list stillari va switch interfeysi ta'minlanadi.

CSS
body {
  background-color: #f4f6f9;
  font-family: 'Inter', sans-serif;
  margin: 0;
  padding: 20px;
}

.catalog-container {
  max-width: 900px;
  margin: 0 auto;
  background: #ffffff;
  padding: 25px;
  border-radius: 12px;
  box-shadow: 0 5px 20px rgba(0,0,0,0.05);
}

h1 {
  text-align: center;
  color: #1e293b;
  margin-bottom: 30px;
}

/* Filtrlar Paneli */
.filters-section {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  justify-content: space-between;
  align-items: center;
  background: #f8fafc;
  padding: 15px;
  border-radius: 8px;
}

.filter-group {
  display: flex;
  flex-direction: column;
  gap: 5px;
  min-width: 180px;
}

.filter-group label {
  font-size: 0.85rem;
  color: #64748b;
  font-weight: 600;
}

.filter-group select, 
.filter-group input[type="range"] {
  padding: 8px;
  border-radius: 6px;
  border: 1px solid #cbd5e1;
  font-size: 0.95rem;
}

/* View Toggle tugmalari */
.view-toggle {
  flex-direction: row !important;
  align-items: center;
  gap: 5px;
  margin-top: 15px;
}

.view-toggle button {
  padding: 6px 12px;
  border: 1px solid #cbd5e1;
  background: white;
  cursor: pointer;
  border-radius: 4px;
}

.view-toggle button.active {
  background: #0ea5e9;
  color: white;
  border-color: #0ea5e9;
}

/* Early Return yuklanish va xato stillari */
.status-container {
  text-align: center;
  padding: 40px;
  font-size: 1.2rem;
  font-weight: bold;
}
.status-container.error { color: #ef4444; }
.status-container.loading { color: #3b82f6; }

/* Bo'sh holat */
.empty-state {
  text-align: center;
  padding: 50px;
  font-size: 1.3rem;
  color: #94a3b8;
  font-weight: 500;
}

/* --- Switch Pattern UI: Grid ko'rinishi --- */
.products-grid-view {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
  margin-top: 20px;
}

.product-card {
  background: white;
  border: 1px solid #e2e8f0;
  padding: 20px;
  border-radius: 8px;
  position: relative;
  box-shadow: 0 2px 5px rgba(0,0,0,0.02);
}

.product-card h3 {
  margin: 0 0 10px 0;
  font-size: 1.1rem;
  color: #1e293b;
}

.product-card .category {
  color: #64748b;
  font-size: 0.85rem;
  margin-bottom: 15px;
}

.product-card .price {
  font-size: 1.2rem;
  font-weight: bold;
  color: #0f172a;
  margin: 0;
}

/* --- Switch Pattern UI: List ko'rinishi --- */
.products-list-view {
  display: flex;
  flex-direction: column;
  gap: 10px;
  margin-top: 20px;
}

.product-list-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 12px 20px;
  background: #f8fafc;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
}

.p-name { font-weight: 600; width: 40%; }
.p-cat { color: #64748b; width: 30%; }
.p-price { font-weight: bold; color: #0ea5e9; width: 15%; text-align: right;}

/* --- Shartli qoida: Mavjud bo'lmagan mahsulotlar (Opacity 0.4 va Maxsus belgi) --- */
.not-available {
  opacity: 0.4; /* Shart bajarildi */
  filter: grayscale(40%);
}

.status-tag {
  position: absolute;
  top: 10px;
  right: 10px;
  background: #fee2e2;
  color: #ef4444;
  padding: 2px 6px;
  border-radius: 4px;
  font-size: 0.75rem;
  font-weight: bold;
}

.badge {
  background: #ef4444;
  color: white;
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 0.75rem;
}
Amaldagi muhim texnikalar:
Early Return: Komponent boshida loading va error holatlari tekshirilib, agar ular mavjud bo'lsa, asosiy JSX'ga o'tmasdan darhol javob qaytariladi (return).

Switch Pattern: viewMode holatiga qarab (Grid yoki List) butun boshli UI ko'rinishi JavaScript switch operatori orqali dinamik render qilinadi.

Mavjud emas (Opacity 0.4): Agarda mahsulotning available qiymati false bo'lsa, CSS orqali .not-available klassi yuklanadi va element xiralashadi hamda maxsus belgi (🚫) chiqadi.

To'g'ri key ishlatilishi: Ro'yxat render bo'layotganda map((product) => ...) ichida har doim key={product.id} berilgan, bu React render tizimini optimal ishlatishga yordam beradi.

Enter Key: Input ichida yozib Enter bosilganda ham todo ro'yxatga qo'shiladi (onKeyDown hodisasi orqali).
