# react
Mana, siz aytgan barcha talablarga javob beradigan, bitta universal o'zgartirish funksiyasi (name atributi orqali) va real-time validatsiyaga ega bo'lgan to'liq Forma komponenti (FormApp.js).

FormApp.js kodi
JavaScript
import React, { useState } from 'react';
import './FormApp.css';

export default function FormApp() {
  // 1. Barcha maydonlar uchun yagona state (Yaxshi amaliyot)
  const [formData, setFormData] = useState({
    ism: '',
    email: '',
    parol: '',
    parol2: '',
    yosh: '',
    jins: 'erkak',
    obuna: false,
    izoh: ''
  });

  // UI holatlarini boshqarish uchun statelar
  const [submitted, setSubmitted] = useState(false); // Submit tugmasi bosilganini bilish uchun
  const [loading, setLoading] = useState(false);
  const [success, setSuccess] = useState(false);

  // 2. Bitta universal o'zgartirish funksiyasi (`name` atributi yordamida)
  const ozgartir = (e) => {
    const { name, value, type, checked } = e.target;
    
    setFormData((prevData) => ({
      ...prevData,
      // Agar element checkbox bo'lsa checked, aks holda value qiymatini oladi
      [name]: type === 'checkbox' ? checked : value
    }));
  };

  // 3. Real-time validatsiya (Derived State — har renderda qayta hisoblanadi)
  const xatoliklar = {};
  
  if (!formData.ism.trim()) xatoliklar.ism = "Ism kiritilishi shart";
  
  if (!formData.email.includes('@')) {
    xatoliklar.email = "To'g'ri email kiriting (tarkibida '@' bo'lsin)";
  }
  
  if (formData.parol.length < 6) {
    xatoliklar.parol = "Parol kamida 6 ta belgidan iborat bo'lishi kerak";
  }
  
  if (formData.parol !== formData.parol2) {
    xatoliklar.parol2 = "Parollar bir-biriga mos kelmadi";
  }
  
  if (!formData.yosh || Number(formData.yosh) <= 0) {
    xatoliklar.yosh = "To'g'ri yosh kiriting";
  }

  // Forma haqiqatdan ham to'g'rimi? (Hamma xatolar yo'qligini tekshirish)
  const isFormValid = Object.keys(xatoliklar).length === 0;

  // 4. Async submit imitatsiyasi (`setTimeout` yordamida)
  const handleSubmit = (e) => {
    e.preventDefault();
    setSubmitted(true); // Submit bosilganini belgilaymiz (shundan keyin xatolar ko'rinadi)

    if (!isFormValid) return; // Agar xatolik bo'lsa yubormaydi

    setLoading(true);
    setSuccess(false);

    setTimeout(() => {
      setLoading(false);
      setSuccess(true);
      // Formani tozalash
      setFormData({
        ism: '', email: '', parol: '', parol2: '', yosh: '', jins: 'erkak', obuna: false, izoh: ''
      });
      setSubmitted(false); // Xatolik xabarlarini ham yashiramiz
    }, 2000); // 2 soniya kuttirish
  };

  return (
    <div className="form-container">
      <h2>Ro'yxatdan o'tish formasi</h2>

      {/* Muvaffaqiyat xabari */}
      {success && <div className="success-alert">🎉 Forma muvaffaqiyatli yuborildi!</div>}

      <form onSubmit={handleSubmit} noValidate>
        
        {/* Text Input (Ism) */}
        <div className="form-group">
          <label>Ism:</label>
          <input 
            type="text" 
            name="ism" 
            value={formData.ism} 
            onChange={ozgartir} 
          />
          {submitted && xatoliklar.ism && <span className="error-text">{xatoliklar.ism}</span>}
        </div>

        {/* Email Input */}
        <div className="form-group">
          <label>Email:</label>
          <input 
            type="email" 
            name="email" 
            value={formData.email} 
            onChange={ozgartir} 
          />
          {submitted && xatoliklar.email && <span className="error-text">{xatoliklar.email}</span>}
        </div>

        {/* Password Input (Parol) */}
        <div className="form-group">
          <label>Parol:</label>
          <input 
            type="password" 
            name="parol" 
            value={formData.parol} 
            onChange={ozgartir} 
          />
          {submitted && xatoliklar.parol && <span className="error-text">{xatoliklar.parol}</span>}
        </div>

        {/* Password Input 2 (Parolni takrorlash) */}
        <div className="form-group">
          <label>Parolni takrorlang:</label>
          <input 
            type="password" 
            name="parol2" 
            value={formData.parol2} 
            onChange={ozgartir} 
          />
          {submitted && xatoliklar.parol2 && <span className="error-text">{xatoliklar.parol2}</span>}
        </div>

        {/* Number Input (Yosh) */}
        <div className="form-group">
          <label>Yosh:</label>
          <input 
            type="number" 
            name="yosh" 
            value={formData.yosh} 
            onChange={ozgartir} 
          />
          {submitted && xatoliklar.yosh && <span className="error-text">{xatoliklar.yosh}</span>}
        </div>

        {/* Select (Jins) */}
        <div className="form-group">
          <label>Jins:</label>
          <select name="jins" value={formData.jins} onChange={ozgartir}>
            <option value="erkak">Erkak</option>
            <option value="ayol">Ayol</option>
          </select>
        </div>

        {/* Radio Buttons (Kanal yoki guruh - qo'shimcha tur sifatida) */}
        <div className="form-group-row">
          <label>Radio tanlov: </label>
          <label>
            <input 
              type="radio" 
              name="jins" 
              value="erkak" 
              checked={formData.jins === 'erkak'} 
              onChange={ozgartir} 
            /> Erkak
          </label>
          <label>
            <input 
              type="radio" 
              name="jins" 
              value="ayol" 
              checked={formData.jins === 'ayol'} 
              onChange={ozgartir} 
            /> Ayol
          </label>
        </div>

        {/* Textarea (Izoh) */}
        <div className="form-group">
          <label>O'zingiz haqingizda qo'shimcha izoh:</label>
          <textarea 
            name="izoh" 
            value={formData.izoh} 
            onChange={ozgartir} 
            rows="3"
          />
        </div>

        {/* Checkbox (Obuna) */}
        <div className="form-group-checkbox">
          <input 
            type="checkbox" 
            id="obuna" 
            name="obuna" 
            checked={formData.obuna} 
            onChange={ozgartir} 
          />
          <label htmlFor="obuna">Yangiliklarga obuna bo'lish</label>
        </div>

        {/* Submit tugmasi (Form invalid bo'lsa yoki loading vaqtida disabled bo'ladi) */}
        <button 
          type="submit" 
          className="submit-btn" 
          disabled={!isFormValid || loading}
        >
          {loading ? 'Yuklanmoqda...' : 'Yuborish'}
        </button>

      </form>
    </div>
  );
}
FormApp.css kodi
CSS
body {
  background-color: #f1f5f9;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  padding: 20px;
}

.form-container {
  max-width: 500px;
  margin: 30px auto;
  background: white;
  padding: 30px;
  border-radius: 10px;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}

h2 {
  text-align: center;
  margin-bottom: 25px;
  color: #1e293b;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 6px;
  margin-bottom: 16px;
}

.form-group label {
  font-size: 0.9rem;
  font-weight: 600;
  color: #475569;
}

.form-group input, 
.form-group select, 
.form-group textarea {
  padding: 10px;
  border: 1px solid #cbd5e1;
  border-radius: 6px;
  font-size: 0.95rem;
  outline: none;
  transition: border 0.2s;
}

.form-group input:focus, 
.form-group select:focus, 
.form-group textarea:focus {
  border-color: #3b82f6;
}

.form-group-row {
  display: flex;
  gap: 15px;
  align-items: center;
  margin-bottom: 16px;
  font-size: 0.95rem;
}

.form-group-checkbox {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 20px;
  cursor: pointer;
}

.form-group-checkbox label {
  cursor: pointer;
  font-size: 0.95rem;
}

/* Xatolik xabarlari */
.error-text {
  color: #ef4444;
  font-size: 0.8rem;
  font-weight: 500;
}

/* Muvaffaqiyat xabari */
.success-alert {
  background-color: #dcfce7;
  color: #15803d;
  padding: 12px;
  border-radius: 6px;
  margin-bottom: 20px;
  text-align: center;
  font-weight: 600;
}

/* Submit Tugmasi */
.submit-btn {
  width: 100%;
  padding: 12px;
  background-color: #3b82f6;
  color: white;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: bold;
  cursor: pointer;
  transition: background 0.2s;
}

.submit-btn:hover:not(:disabled) {
  background-color: #2563eb;
}

/* Tugma o'chiq holati (Forma xato bo'lsa yoki yuklanayotgan bo'lsa) */
.submit-btn:disabled {
  background-color: #94a3b8;
  cursor: not-allowed;
  opacity: 0.7;
}
Kod qanday ishlamoqda:
Bitta universal ozgartir funksiyasi: Har bir inputda name atributi bor (masalan, name="email"). Funksiya e.target.name orqali aynan qaysi maydon o'zgarganini aniqlaydi va bitta state obyektini yangilaydi. type === 'checkbox' sharti esa checkbox elementining holatini to'g'ri boshqarishni ta'minlaydi.

Real-time validatsiya va Submit'dan keyingi xatolar: xatoliklar obyekti har bir klavisha bosilganda (onChange bo'lganda) qayta hisoblanadi. Ammo bu xatolar ekranda darhol chiqmaydi. Qachonki foydalanuvchi bir marta submit tugmasini bossa, submitted state true bo'ladi va shundan keyingina ekranda xatolar ko'rinishni boshlaydi.

Disabled Button: !isFormValid sharti orqali agar xatoliklar obyektida biror xato bo'lsa, tugma avtomatik ravishda disabled (batafsil bosib bo'lmaydigan) holatga o'tadi.

Async imitatsiya & Loading: Submit bosilganda setTimeout orqali 2 soniyali kutish hosil qilinadi, tugma ichidagi yozuv esa Loading state orqali "Yuklanmoqda..." ga o'zgaradi.
