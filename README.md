<!DOcTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF=8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Диор Ошибка</title>
    <style>
        body{
            margin: 0;
            font-family: sans-serif;
        }
        .header{
            background-color: #ffffff;
            color: rgb(48, 34, 34);
            padding: 15px 20px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .burger{
            cursor: pointer;
        }
        .burger-line{
            width: 25px;
            height: 3px;
            background-color: rgb(224, 0, 0);
            margin: 5px 0;
        }
        .naw-menu{
            display: none;
            list-style: none;
            padding: 0;
            margin: 0;
            background-color: #444;
            position: absolute;
            top: 60px;
            right: 20px;
            width: 200px;
            border-radius: 5px;
        }
        .naw-menu li a {
            display: block;
            color: white;
            padding: 10px 15px;
            text-decoration: none;
            border-bottom: 1px solid #555;
        }
        .naw-menu li:last-child a {
            border-bottom: none;
        }
        .naw-menu li a:hover {
            background-color: #555;
        }
        .content {
            padding: 20px;
        }
        .news_title {
            margin-top: 0;
            font-size: 0.9em;
        }
        a {
            text-decoration: none;
            color: #000;
        }
    </style>
</head>
<body>
    <header class="haeder">
        <div class="burger" id="burger">
            <div class="burger-line"></div>
            <div class="burger-line"></div>
            <div class="burger-line"></div>
        </div>
    </header>
    <ul class="nav-menu" id="navmenu">
        <li><a href="Dior.html">главная</a></li>
        <li><a href="about.html">Обо мне</a></li>
        <li><a href="games.html">Игры</a></li>
        <li><a href="support.html">Поддержка</a></li>
        <li><a href="contacts.html">Контакты</a></li>
    </ul>
    <div class="content">
        <h1>новости</h1>
        <div class="news-item">
            <h2 class="news-title">Запуска моего сайта</h2>
            <p class="news-date">4 марта 2026</p>
            <p>Сегодня 4 марта 2026 году, я пытаюсь создать сайт.</p>
        </div>
    </div>

    <script>
        // Находим наши элементы на странице
        const burger = document.getElementById('burger');
        const navmenu = document.getElementById('navmenu');

        // Вешаем на бургер (три линии) обработчик клика
        burger.addEventListener('click', function() {
            // Проверяем: если меню скрыто (display: none)...
            if (navmenu.style.display === 'block') {
                navmenu.style.display = 'none'; // ...то прячем его
            } else {
                navmenu.style.display = 'block'; // ...иначе показываем
            }
        });
    </script>
</body>
</html>
