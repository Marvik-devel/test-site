<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Приглашение на свадьбу | Виктор и Анастасия</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Georgia', serif;
        }

        body {
            background: linear-gradient(135deg, #e6f2ff 0%, #f0f8ff 100%);
            color: #2c3e50;
            line-height: 1.6;
            overflow-x: hidden;
        }

        .background-flowers {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: -1;
            opacity: 0.15;
        }

        .flower {
            position: absolute;
            opacity: 0.6;
        }

        .flower-1 {
            top: 10%;
            left: 5%;
            font-size: 40px;
            color: #5d8aa8;
            transform: rotate(15deg);
        }

        .flower-2 {
            top: 25%;
            right: 8%;
            font-size: 35px;
            color: #4682b4;
            transform: rotate(-10deg);
        }

        .flower-3 {
            bottom: 20%;
            left: 10%;
            font-size: 45px;
            color: #6a9fb5;
            transform: rotate(5deg);
        }

        .flower-4 {
            bottom: 15%;
            right: 12%;
            font-size: 30px;
            color: #7ba7cc;
            transform: rotate(-15deg);
        }

        .flower-5 {
            top: 60%;
            left: 15%;
            font-size: 38px;
            color: #5d8aa8;
            transform: rotate(20deg);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background: rgba(255, 255, 255, 0.7);
            backdrop-filter: blur(10px);
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 20px;
            border-bottom: 1px solid rgba(91, 138, 168, 0.3);
        }

        .names {
            font-size: 4rem;
            margin-bottom: 20px;
            color: #2c3e50;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.1);
        }

        .date {
            font-size: 1.8rem;
            margin-bottom: 30px;
            color: #5d8aa8;
            background: rgba(255, 255, 255, 0.6);
            padding: 10px 25px;
            border-radius: 50px;
            backdrop-filter: blur(5px);
        }

        .invitation-text {
            font-size: 1.3rem;
            max-width: 700px;
            margin-bottom: 40px;
            background: rgba(255, 255, 255, 0.6);
            padding: 20px 30px;
            border-radius: 15px;
            backdrop-filter: blur(5px);
            line-height: 1.8;
        }

        /* Main sections */
        section {
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 50px;
            color: #2c3e50;
            position: relative;
        }

        .section-title:after {
            content: '';
            display: block;
            width: 100px;
            height: 3px;
            background: #5d8aa8;
            margin: 15px auto;
            border-radius: 3px;
        }

        /* Details */
        .details-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .detail-card {
            background: rgba(255, 255, 255, 0.7);
            padding: 30px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
            text-align: center;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(91, 138, 168, 0.2);
            transition: transform 0.3s ease;
        }

        .detail-card:hover {
            transform: translateY(-10px);
        }

        .detail-card h3 {
            font-size: 1.5rem;
            margin-bottom: 15px;
            color: #2c3e50;
        }

        .detail-card p {
            margin-bottom: 10px;
        }

        .icon {
            font-size: 2.5rem;
            color: #5d8aa8;
            margin-bottom: 15px;
        }

        /* Form */
        .form-container {
            max-width: 800px;
            margin: 0 auto;
            background: rgba(255, 255, 255, 0.7);
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08);
            backdrop-filter: blur(5px);
            border: 1px solid rgba(91, 138, 168, 0.2);
        }

        .form-group {
            margin-bottom: 25px;
        }

        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
            color: #2c3e50;
        }

        input, select, textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid rgba(91, 138, 168, 0.3);
            border-radius: 8px;
            font-size: 1rem;
            background: rgba(255, 255, 255, 0.8);
            transition: all 0.3s ease;
        }

        input:focus, select:focus, textarea:focus {
            outline: none;
            border-color: #5d8aa8;
            box-shadow: 0 0 0 2px rgba(91, 138, 168, 0.2);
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
            background: linear-gradient(135deg, #5d8aa8 0%, #4682b4 100%);
            color: white;
            border: none;
            padding: 15px 30px;
            font-size: 1.1rem;
            border-radius: 50px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: block;
            margin: 0 auto;
            box-shadow: 0 4px 15px rgba(91, 138, 168, 0.3);
        }

        button:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(91, 138, 168, 0.4);
        }

        /* Countdown */
        .countdown {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
        }

        .countdown-item {
            background: rgba(255, 255, 255, 0.7);
            padding: 15px;
            border-radius: 10px;
            min-width: 80px;
            text-align: center;
            backdrop-filter: blur(5px);
            border: 1px solid rgba(91, 138, 168, 0.2);
        }

        .countdown-number {
            font-size: 2rem;
            font-weight: bold;
            color: #2c3e50;
        }

        .countdown-label {
            font-size: 0.9rem;
            color: #5d8aa8;
            margin-top: 5px;
        }

        /* Footer */
        footer {
            background: rgba(44, 62, 80, 0.9);
            color: white;
            text-align: center;
            padding: 40px 0;
            backdrop-filter: blur(5px);
        }

        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 20px;
        }

        .social-icons {
            display: flex;
            gap: 20px;
            margin-top: 15px;
        }

        .social-icons a {
            color: white;
            font-size: 1.5rem;
            transition: color 0.3s ease;
        }

        .social-icons a:hover {
            color: #a8d1e6;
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
            
            .countdown {
                flex-wrap: wrap;
            }
            
            .flower {
                display: none;
            }
        }
    </style>
</head>
<body>
    <!-- Background flowers -->
    <div class="background-flowers">
        <div class="flower flower-1">✿</div>
        <div class="flower flower-2">❀</div>
        <div class="flower flower-3">✾</div>
        <div class="flower flower-4">❁</div>
        <div class="flower flower-5">✽</div>
    </div>

    <!-- Header with invitation -->
    <header>
        <h1 class="names">Анна & Алексей</h1>
        <p class="date">15 июля 2023 года</p>
        <p class="invitation-text">Дорогие друзья и родные! Приглашаем вас разделить с нами радость нашего бракосочетания и стать свидетелями начала нашего совместного пути.</p>
        
        <!-- Countdown -->
        <div class="countdown">
            <div class="countdown-item">
                <div class="countdown-number" id="days">00</div>
                <div class="countdown-label">дней</div>
            </div>
            <div class="countdown-item">
                <div class="countdown-number" id="hours">00</div>
                <div class="countdown-label">часов</div>
            </div>
            <div class="countdown-item">
                <div class="countdown-number" id="minutes">00</div>
                <div class="countdown-label">минут</div>
            </div>
            <div class="countdown-item">
                <div class="countdown-number" id="seconds">00</div>
                <div class="countdown-label">секунд</div>
            </div>
        </div>
    </header>

    <!-- Details section -->
    <section id="details">
        <div class="container">
            <h2 class="section-title">Детали мероприятия</h2>
            <div class="details-grid">
                <div class="detail-card">
                    <div class="icon"><i class="fas fa-church"></i></div>
                    <h3>Церемония</h3>
                    <p>Дворец бракосочетания №1</p>
                    <p>ул. Венчальная, 15</p>
                    <p>15:00</p>
                </div>
                <div class="detail-card">
                    <div class="icon"><i class="fas fa-glass-cheers"></i></div>
                    <h3>Банкет</h3>
                    <p>Ресторан "Лебединое озеро"</p>
                    <p>ул. Праздничная, 28</p>
                    <p>17:30</p>
                </div>
                <div class="detail-card">
                    <div class="icon"><i class="fas fa-tshirt"></i></div>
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
            <div class="footer-content">
                <p>С любовью, Анна и Алексей</p>
                <p>По всем вопросам: +7 (123) 456-78-90</p>
                <div class="social-icons">
                    <a href="#"><i class="fab fa-instagram"></i></a>
                    <a href="#"><i class="fab fa-vk"></i></a>
                    <a href="#"><i class="fab fa-telegram"></i></a>
                </div>
            </div>
        </div>
    </footer>

    <script>
        // Countdown timer
        function updateCountdown() {
            const weddingDate = new Date('July 15, 2023 15:00:00').getTime();
            const now = new Date().getTime();
            const timeLeft = weddingDate - now;
            
            const days = Math.floor(timeLeft / (1000 * 60 * 60 * 24));
            const hours = Math.floor((timeLeft % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
            const minutes = Math.floor((timeLeft % (1000 * 60 * 60)) / (1000 * 60));
            const seconds = Math.floor((timeLeft % (1000 * 60)) / 1000);
            
            document.getElementById('days').textContent = days.toString().padStart(2, '0');
            document.getElementById('hours').textContent = hours.toString().padStart(2, '0');
            document.getElementById('minutes').textContent = minutes.toString().padStart(2, '0');
            document.getElementById('seconds').textContent = seconds.toString().padStart(2, '0');
        }
        
        setInterval(updateCountdown, 1000);
        updateCountdown();
        
        // Form handling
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