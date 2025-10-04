<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Приглашение на свадьбу | Анна и Алексей</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Georgia', serif;
        }

        body {
            background-color: #fefaf6;
            color: #5a4a42;
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: linear-gradient(rgba(255, 255, 255, 0.9), rgba(255, 255, 255, 0.7)), 
                        url('https://images.unsplash.com/photo-1519225421980-715cb0215aed?ixlib=rb-1.2.1&auto=format&fit=crop&w=1350&q=80');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
        }

        .names {
            font-size: 4rem;
            margin-bottom: 20px;
            color: #8b6b61;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }

        .date {
            font-size: 1.5rem;
            margin-bottom: 30px;
            color: #a1887f;
        }

        .invitation-text {
            font-size: 1.2rem;
            max-width: 600px;
            margin-bottom: 40px;
        }

        /* Main sections */
        section {
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 50px;
            color: #8b6b61;
        }

        /* Details */
        .details-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .detail-card {
            background: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            text-align: center;
        }

        .detail-card h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #8b6b61;
        }

        /* Form */
        .form-container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            padding: 40px;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }

        .form-group {
            margin-bottom: 25px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px;
            border: 1px solid #ddd;
            border-radius: 5px;
            font-size: 1rem;
        }

        .checkbox-group {
            display: flex;
            align-items: center;
            margin-bottom: 15px;
        }

        .checkbox-group input {
            width: auto;
            margin-right: 10px;
        }

        button {
            background-color: #8b6b61;
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.1rem;
            border-radius: 5px;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        button:hover {
            background-color: #6d4c41;
        }

        /* Footer */
        footer {
            background-color: #8b6b61;
            color: white;
            text-align: center;
            padding: 30px 0;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .names {
                font-size: 2.5rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
            
            .form-container {
                padding: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- Header with invitation -->
    <header>
        <h1 class="names">Анна & Алексей</h1>
        <p class="date">15 июля 2023 года</p>
        <p class="invitation-text">Дорогие друзья и родные! Приглашаем вас разделить с нами радость нашего бракосочетания и стать свидетелями начала нашего совместного пути.</p>
    </header>

    <!-- Details section -->
    <section id="details">
        <div class="container">
            <h2 class="section-title">Детали мероприятия</h2>
            <div class="details-grid">
                <div class="detail-card">
                    <h3>Церемония</h3>
                    <p>Дворец бракосочетания №1</p>
                    <p>ул. Венчальная, 15</p>
                    <p>15:00</p>
                </div>
                <div class="detail-card">
                    <h3>Банкет</h3>
                    <p>Ресторан "Лебединое озеро"</p>
                    <p>ул. Праздничная, 28</p>
                    <p>17:30</p>
                </div>
                <div class="detail-card">
                    <h3>Дресс-код</h3>
                    <p>Вечерние наряды</p>
                    <p>Цветовая палитра: пастельные тона</p>
                </div>
            </div>
        </div>
    </section>

    <!-- RSVP Form -->
    <section id="rsvp">
        <div class="container">
            <h2 class="section-title">Подтвердите участие</h2>
            <div class="form-container">
                <form id="rsvp-form">
                    <div class="form-group">
                        <label for="name">Ваше имя и фамилия *</label>
                        <input type="text" id="name" name="name" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="email">Электронная почта *</label>
                        <input type="email" id="email" name="email" required>
                    </div>
                    
                    <div class="form-group">
                        <label for="phone">Номер телефона</label>
                        <input type="tel" id="phone" name="phone">
                    </div>
                    
                    <div class="form-group">
                        <label for="guests">Количество гостей *</label>
                        <select id="guests" name="guests" required>
                            <option value="" disabled selected>Выберите количество</option>
                            <option value="1">1</option>
                            <option value="2">2</option>
                            <option value="3">3</option>
                            <option value="4">4</option>
                            <option value="5">5+</option>
                        </select>
                    </div>
                    
                    <div class="form-group">
                        <label for="attendance">Присутствие на мероприятиях *</label>
                        <div class="checkbox-group">
                            <input type="checkbox" id="ceremony" name="ceremony" value="yes">
                            <label for="ceremony">Церемония бракосочетания</label>
                        </div>
                        <div class="checkbox-group">
                            <input type="checkbox" id="reception" name="reception" value="yes">
                            <label for="reception">Банкет</label>
                        </div>
                    </div>
                    
                    <div class="form-group">
                        <label for="diet">Особые пожелания по питанию</label>
                        <textarea id="diet" name="diet" rows="3"></textarea>
                    </div>
                    
                    <div class="form-group">
                        <label for="message">Ваши пожелания молодоженам</label>
                        <textarea id="message" name="message" rows="4"></textarea>
                    </div>
                    
                    <button type="submit">Отправить ответ</button>
                </form>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <p>С любовью, Анна и Алексей</p>
            <p>По всем вопросам: +7 (123) 456-78-90</p>
        </div>
    </footer>

    <script>
        document.getElementById('rsvp-form').addEventListener('submit', function(e) {
            e.preventDefault();
            
            // Сбор данных формы
            const formData = {
                name: document.getElementById('name').value,
                email: document.getElementById('email').value,
                phone: document.getElementById('phone').value,
                guests: document.getElementById('guests').value,
                ceremony: document.getElementById('ceremony').checked,
                reception: document.getElementById('reception').checked,
                diet: document.getElementById('diet').value,
                message: document.getElementById('message').value
            };
            
            // В реальном приложении здесь был бы код для отправки данных на сервер
            console.log('Данные формы:', formData);
            
            // Показываем сообщение об успешной отправке
            alert('Спасибо! Ваш ответ успешно отправлен. Мы с нетерпением ждём встречи с вами!');
            
            // Очищаем форму
            document.getElementById('rsvp-form').reset();
        });
    </script>
</body>
</html>