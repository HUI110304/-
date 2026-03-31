<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>巧慧的自動記帳助手</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root {
            --navy: #1F3864;
            --blue: #2E75B6;
            --lblue: #EBF3FB;
            --amber: #FFE699;
            --white: #FFFFFF;
        }
        body {
            font-family: 'PingFang TC', 'Microsoft JhengHei', sans-serif;
            margin: 0;
            background-color: var(--lblue);
            color: #333;
        }
        header {
            background-color: var(--navy);
            color: var(--white);
            padding: 20px;
            text-align: center;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }
        .container {
            padding: 15px;
            max-width: 500px;
            margin: auto;
        }
        .card {
            background: var(--white);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
            border: 1px solid #BDD7EE;
        }
        h2 { color: var(--navy); font-size: 1.2rem; margin-top: 0; }
        .stat-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 10px;
        }
        .stat-item {
            background: var(--lblue);
            padding: 15px;
            border-radius: 10px;
            text-align: center;
        }
        .stat-value {
            font-weight: bold;
            font-size: 1.2rem;
            color: var(--blue);
        }
        .transaction {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px 0;
            border-bottom: 1px solid #eee;
        }
        .category-tag {
            font-size: 0.75rem;
            padding: 2px 8px;
            border-radius: 5px;
            font-weight: bold;
        }
        .cat-shopee { background: #FFD966; }
        .cat-netflix { background: #9DC3E6; }
    </style>
</head>
<body>

<header>
    <h1 style="margin:0; font-size: 1.4rem;">📊 巧慧的雲端帳本</h1>
    <p style="font-size: 0.8rem; opacity: 0.8;">Gmail 自動抓取系統 v1.0</p>
</header>

<div class="container">
    <div class="card">
        <h2>📊 本月支出總覽</h2>
        <div class="stat-grid">
            <div class="stat-item">
                <div style="font-size: 0.8rem;">總支出</div>
                <div class="stat-value">NT$ 12,450</div>
            </div>
            <div class="stat-item">
                <div style="font-size: 0.8rem;">交易筆數</div>
                <div class="stat-value">24 筆</div>
            </div>
        </div>
        <canvas id="myChart" style="margin-top:20px;"></canvas>
    </div>

    <div class="card">
        <h2>📅 最近交易 (自動分類)</h2>
        <div class="transaction">
            <div>
                <span class="category-tag cat-shopee">網路購物</span>
                <div style="font-weight:bold; margin-top:5px;">蝦皮購物 Shopee</div>
            </div>
            <div style="color: #C00000; font-weight:bold;">-NT$ 1,580</div>
        </div>
        <div class="transaction">
            <div>
                <span class="category-tag cat-netflix">訂閱服務</span>
                <div style="font-weight:bold; margin-top:5px;">Netflix Subscription</div>
            </div>
            <div style="color: #C00000; font-weight:bold;">-NT$ 390</div>
        </div>
    </div>
</div>

<script>
    const ctx = document.getElementById('myChart').getContext('2d');
    new Chart(ctx, {
        type: 'bar',
        data: {
            labels: ['1月', '2月', '3月'],
            datasets: [{
                label: '月支出額',
                data: [9800, 11000, 12450],
                backgroundColor: '#2E75B6',
                borderRadius: 5
            }]
        },
        options: {
            plugins: { legend: { display: false } },
            scales: { y: { beginAtZero: true } }
        }
    });
</script>

</body>
</html># -
