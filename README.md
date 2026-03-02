<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Свадьба Дмитрия и Вероники</title>

<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600&family=Montserrat:wght@300;400&display=swap" rel="stylesheet">

<style>
    body {
        margin: 0;
        padding: 0;
        font-family: 'Montserrat', sans-serif;
        background: linear-gradient(rgba(245,248,244,0.9), rgba(245,248,244,0.9)),
                    url('https://images.unsplash.com/photo-1501004318641-b39e6451bec6?auto=format&fit=crop&w=1400&q=80') no-repeat center/cover;
        color: #2f3e2f;
        display: flex;
        justify-content: center;
        align-items: center;
        height: 100vh;
        text-align: center;
    }

    .card {
        background: rgba(255, 255, 255, 0.85);
        padding: 50px 40px;
        max-width: 600px;
        border-radius: 20px;
        box-shadow: 0 10px 40px rgba(0,0,0,0.1);
        backdrop-filter: blur(6px);
    }

    h1 {
        font-family: 'Playfair Display', serif;
        font-size: 36px;
        font-weight: 600;
        margin-bottom: 10px;
        color: #1f2f1f;
    }

    .names {
        font-family: 'Playfair Display', serif;
        font-size: 28px;
        margin: 15px 0;
        color: #3e5f3e;
    }

    .date {
        font-size: 18px;
        letter-spacing: 2px;
        margin-bottom: 30px;
        color: #4a6b4a;
    }

    p {
        font-size: 16px;
        line-height: 1.6;
        margin-bottom: 25px;
    }

    .footer {
        margin-top: 20px;
        font-size: 14px;
        color: #5f7a5f;
    }

    .btn {
        display: inline-block;
        margin-top: 20px;
        padding: 12px 28px;
        background-color: #4f6f4f;
        color: white;
        text-decoration: none;
        border-radius: 30px;
        transition: 0.3s;
    }

    .btn:hover {
        background-color: #3d553d;
    }

    @media (max-width: 600px) {
        .card {
            margin: 20px;
            padding: 30px 20px;
        }
        h1 {
            font-size: 28px;
        }
        .names {
            font-size: 22px;
        }
    }
</style>
</head>

<body>

<div class="card">
    <h1>Приглашение на свадьбу</h1>

    <div class="names">
        Дмитрия и Вероники
    </div>

    <div class="date">
        02.02.2026
    </div>

    <p>
        Мы решили, что вместо большой свадьбы хотим разделить этот день 
        с самыми близкими.
    </p>

    <p>
        Нам важно не шоу, а тепло.  
        Спасибо, что вы рядом!
    </p>

    <a href="#" class="btn">Подтвердить присутствие</a>

    <div class="footer">
        С любовью 🤍
    </div>
</div>

</body>
</html>
