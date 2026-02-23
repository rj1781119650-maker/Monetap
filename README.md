<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title> Bost Teacher Youtube </title>
   
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <script src='//libtl.com/sdk.js' data-zone='10645035' data-sdk='show_10645035'></script>
    
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.2/css/all.min.css">
    <style>
        :root {
            --primary: #8B5CF6;
            --primary-dark: #7C3AED;
            --secondary: #10B981;
            --accent: #F59E0B;
            --danger: #EF4444;
            --dark: #1F2937;
            --darker: #111827;
            --light: #F9FAFB;
            --gray: #6B7280;
            --card-bg: #FFFFFF;
            --shadow: 0 10px 25px rgba(0, 0, 0, 0.1);
            --shadow-lg: 0 20px 40px rgba(0, 0, 0, 0.15);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: var(--dark);
            min-height: 100vh;
            padding-bottom: 80px;
        }

        .app-container {
            max-width: 480px;
            margin: 0 auto;
            background: var(--light);
            min-height: 100vh;
            box-shadow: var(--shadow-lg);
            position: relative;
            overflow-x: hidden;
        }

        /* Header */
        .header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white;
            padding: 20px;
            text-align: center;
            position: relative;
            overflow: hidden;
        }

        .header::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%23ffffff' fill-opacity='0.1'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
            opacity: 0.3;
        }

        .header-content { position: relative; z-index: 2; }
        .app-title { font-size: 1.8rem; font-weight: 700; margin-bottom: 5px; }
        .app-subtitle { font-size: 0.9rem; opacity: 0.9; }

        /* User Profile */
        .profile-section { margin-top: -40px; padding: 0 20px; position: relative; z-index: 10; }
        .profile-card {
            background: var(--card-bg);
            border-radius: 20px;
            padding: 70px 20px 20px;
            box-shadow: var(--shadow);
            text-align: center;
            position: relative;
        }

        .profile-pic {
            position: absolute; top: -40px; left: 50%; transform: translateX(-50%);
            width: 80px; height: 80px; border-radius: 50%; border: 4px solid var(--card-bg);
            background: var(--primary); display: flex; align-items: center; justify-content: center;
            color: white; font-size: 2rem; box-shadow: var(--shadow);
        }

        .user-balance {
            display: inline-flex; align-items: center;
            background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%);
            color: white; padding: 8px 20px; border-radius: 50px; font-weight: 600; margin-top: 10px;
        }

        /* Stats */
        .stats-container { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; margin-top: 20px; }
        .stat-item { background: var(--light); padding: 15px 10px; border-radius: 12px; text-align: center; }
        .stat-value { font-size: 1.2rem; font-weight: 700; }
        .stat-label { font-size: 0.75rem; color: var(--gray); }

        /* Content Sections */
        .content-section { padding: 20px; display: none; }
        .content-section.active { display: block; }
        .section-title { font-size: 1.3rem; font-weight: 600; margin-bottom: 20px; display: flex; align-items: center; }
        .section-title i { margin-right: 10px; color: var(--primary); }

        /* Cards */
        .card { background: var(--card-bg); border-radius: 16px; padding: 20px; margin-bottom: 20px; box-shadow: var(--shadow); }
        .card-header { display: flex; align-items: center; margin-bottom: 15px; }
        .card-icon { width: 50px; height: 50px; border-radius: 12px; background: rgba(139, 92, 246, 0.1); display: flex; align-items: center; justify-content: center; margin-right: 15px; color: var(--primary); }
        .card-title { font-weight: 600; flex: 1; }
        .card-badge { background: var(--secondary); color: white; padding: 5px 12px; border-radius: 20px; font-size: 0.8rem; }
        .card-description { color: var(--gray); margin-bottom: 20px; line-height: 1.5; }

        /* Buttons */
        .btn { display: block; width: 100%; padding: 15px; border-radius: 12px; border: none; font-weight: 600; font-size: 1rem; cursor: pointer; text-align: center; text-decoration: none; transition: 0.3s; }
        .btn-primary { background: linear-gradient(135deg, var(--primary) 0%, var(--primary-dark) 100%); color: white; }
        .btn-success { background: linear-gradient(135deg, var(--secondary) 0%, #059669 100%); color: white; }

        /* Referral Link Box */
        .referral-box { display: flex; background: #f3f4f6; padding: 10px; border-radius: 10px; border: 1px dashed var(--primary); margin: 15px 0; }
        .referral-input { flex: 1; border: none; background: transparent; font-size: 0.9rem; color: var(--dark); outline: none; }
        .copy-btn { background: var(--primary); color: white; border: none; padding: 5px 15px; border-radius: 8px; cursor: pointer; }

        /* Bottom Nav */
        .bottom-nav { position: fixed; bottom: 0; left: 0; right: 0; background: var(--card-bg); display: flex; justify-content: space-around; padding: 15px 0; box-shadow: 0 -5px 20px rgba(0, 0, 0, 0.1); z-index: 100; max-width: 480px; margin: 0 auto; }
        .nav-item { display: flex; flex-direction: column; align-items: center; color: var(--gray); text-decoration: none; font-size: 0.7rem; flex: 1; }
        .nav-item i { font-size: 1.3rem; margin-bottom: 5px; }
        .nav-item.active { color: var(--primary); }

        /* Toast & Modal */
        .toast { position: fixed; bottom: 100px; left: 50%; transform: translateX(-50%); background: #333; color: white; padding: 10px 20px; border-radius: 20px; font-size: 0.8rem; opacity: 0; transition: 0.3s; z-index: 2000; }
        .toast.show { opacity: 1; }
        .ad-modal { position: fixed; top: 0; left: 0; width: 100%; height: 100%; background: rgba(0,0,0,0.8); display: none; align-items: center; justify-content: center; z-index: 1000; }
        .ad-modal.show { display: flex; }
        .ad-modal-content { background: white; padding: 30px; border-radius: 20px; text-align: center; width: 80%; }
        .spinner { width: 40px; height: 40px; border: 4px solid #f3f3f3; border-top: 4px solid var(--primary); border-radius: 50%; animation: spin 1s linear infinite; margin: 20px auto; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body>
    <div class="app-container">
        <div class="header">
            <div class="header-content">
                <h1 class="app-title">Earn Money</h1>
                <p class="app-subtitle">Watch ads & earn real money</p>
            </div>
        </div>

        <div class="profile-section">
            <div class="profile-card">
                <div class="profile-pic"><i class="fas fa-user"></i></div>
                <h2 id="userName">User</h2>
                <div class="user-balance">
                    <i class="fas fa-coins" style="margin-right:8px"></i> $<span id="balanceAmount">0.00</span>
                </div>
                <div class="stats-container">
                    <div class="stat-item">
                        <div class="stat-value" id="adsCount">0</div>
                        <div class="stat-label">Watched</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-value" id="refCount">0</div>
                        <div class="stat-label">Referrals</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-value" id="totalEarned">$0.00</div>
                        <div class="stat-label">Total</div>
                    </div>
                </div>
            </div>
        </div>

        <div id="home-section" class="content-section active">
            <div class="card">
                <div class="card-header">
                    <div class="card-icon"><i class="fas fa-play"></i></div>
                    <div class="card-title">Watch & Earn</div>
                    <div class="card-badge">+$0.05</div>
                </div>
                <p class="card-description">Watch ads and earn instantly. Daily limit: 50 ads.</p>
                <button class="btn btn-primary" onclick="startAd()">Watch Ad</button>
            </div>
        </div>

        <div id="referral-section" class="content-section">
            <h2 class="section-title"><i class="fas fa-users"></i> Refer Friends</h2>
            <div class="card">
                <p class="card-description">Invite friends and get 20% of their earnings!</p>
                <div class="referral-box">
                    <input type="text" id="refLinkInput" class="referral-input" value="https://t.me/monetap1_bot?start=user123" readonly>
                    <button class="copy-btn" onclick="copyRef()">Copy</button>
                </div>
                <button class="btn btn-success" onclick="shareRef()">Share on Telegram</button>
            </div>
        </div>

        <div id="withdraw-section" class="content-section">
            <h2 class="section-title"><i class="fas fa-wallet"></i> Withdraw</h2>
            <div class="card">
                <p class="card-description">Minimum withdrawal amount is $5.00.</p>
                <button class="btn btn-primary" onclick="showToast('Minimum $5.00 required')">Withdraw Now</button>
            </div>
        </div>

        <div class="bottom-nav">
            <a href="javascript:void(0)" class="nav-item active" onclick="nav('home', this)"><i class="fas fa-home"></i><span>Home</span></a>
            <a href="javascript:void(0)" class="nav-item" onclick="nav('referral', this)"><i class="fas fa-users"></i><span>Refer</span></a>
            <a href="javascript:void(0)" class="nav-item" onclick="nav('withdraw', this)"><i class="fas fa-wallet"></i><span>Wallet</span></a>
        </div>

        <div class="toast" id="toast"></div>
        <div class="ad-modal" id="adModal">
            <div class="ad-modal-content">
                <h3>Loading Ad...</h3>
                <div class="spinner"></div>
                <button id="claimBtn" class="btn btn-primary" style="display:none" onclick="claimReward()">Claim Reward</button>
            </div>
        </div>
    </div>

    <script>
        // Data
        let balance = 0.00;
        let watched = 0;
        let userId = Math.floor(100000 + Math.random() * 900000);

        // Telegram Integration
        if (window.Telegram && Telegram.WebApp) {
            Telegram.WebApp.ready();
            const user = Telegram.WebApp.initDataUnsafe.user;
            if (user) {
                document.getElementById('userName').innerText = user.first_name;
                userId = user.id;
            }
        }

        // Set Updated Referral Link
        const refLink = `https://t.me/monetap1_bot?start=${userId}`;
        document.getElementById('refLinkInput').value = refLink;

        function nav(sec, el) {
            document.querySelectorAll('.content-section').forEach(s => s.classList.remove('active'));
            document.querySelectorAll('.nav-item').forEach(n => n.classList.remove('active'));
            document.getElementById(sec + '-section').classList.add('active');
            el.classList.add('active');
        }

        function showToast(msg) {
            const t = document.getElementById('toast');
            t.innerText = msg;
            t.classList.add('show');
            setTimeout(() => t.classList.remove('show'), 3000);
        }

        function startAd() {
            document.getElementById('adModal').classList.add('show');
            document.getElementById('claimBtn').style.display = 'none';

            // Monetag Ad Call
            if (typeof show_10645035 === 'function') {
                show_10645035().then(() => {
                    document.querySelector('.spinner').style.display = 'none';
                    document.getElementById('claimBtn').style.display = 'block';
                }).catch(() => {
                    showToast("Ad failed to load. Try again.");
                    document.getElementById('adModal').classList.remove('show');
                });
            } else {
                // Fallback for testing
                setTimeout(() => {
                    document.querySelector('.spinner').style.display = 'none';
                    document.getElementById('claimBtn').style.display = 'block';
                }, 2000);
            }
        }

        function claimReward() {
            balance += 0.05;
            watched += 1;
            updateUI();
            document.getElementById('adModal').classList.remove('show');
            document.querySelector('.spinner').style.display = 'block';
            showToast("Success! $0.05 added.");
        }

        function updateUI() {
            document.getElementById('balanceAmount').innerText = balance.toFixed(2);
            document.getElementById('adsCount').innerText = watched;
            document.getElementById('totalEarned').innerText = "$" + balance.toFixed(2);
        }

        function copyRef() {
            const input = document.getElementById('refLinkInput');
            input.select();
            document.execCommand('copy');
            showToast("Referral link copied!");
        }

        function shareRef() {
            const text = encodeURIComponent(`Join this bot and earn money by watching ads! 💰\nLink: ${refLink}`);
            window.open(`https://t.me/share/url?url=${refLink}&text=${text}`);
        }
    </script>
</body>
</html>
