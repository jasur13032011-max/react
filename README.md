# react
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
