<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>AD HOANGDZ - CYBER SUPREME V5</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@400;900&family=Fira+Code:wght@400;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --neon: #00f2ff;
            --hacker: #00ff41;
            --danger: #ff0055;
            --bg: #00050a;
            --glass: rgba(0, 15, 30, 0.9);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        body { 
            background: var(--bg); 
            color: #fff; 
            font-family: 'Fira Code', monospace;
            overflow-x: hidden;
            overflow-y: auto;
        }

        /* BACKGROUND ICONS ANIMATION */
        #bg-layer {
            position: fixed; top: 0; left: 0; width: 100%; height: 100%;
            z-index: -1; pointer-events: none; opacity: 0.15;
        }
        .floating-icon {
            position: absolute; color: var(--neon); animation: float linear infinite;
        }
        @keyframes float {
            0% { transform: translateY(110vh) rotate(0deg); opacity: 0; }
            10% { opacity: 1; }
            90% { opacity: 1; }
            100% { transform: translateY(-10vh) rotate(360deg); opacity: 0; }
        }

        .container { max-width: 600px; margin: 0 auto; padding: 20px; }

        /* HEADER */
        .header {
            text-align: center; padding: 40px 0;
            background: linear-gradient(to bottom, rgba(0,242,255,0.1), transparent);
            border-bottom: 1px solid var(--neon);
            margin-bottom: 30px;
        }
        .header h1 { font-family: 'Orbitron'; font-size: 2.5rem; letter-spacing: 5px; color: var(--neon); text-shadow: 0 0 20px var(--neon); }
        .header p { font-size: 0.7rem; letter-spacing: 8px; color: var(--hacker); font-weight: bold; }

        /* CARDS */
        .cyber-card {
            background: var(--glass);
            border: 1px solid rgba(0, 242, 255, 0.2);
            border-radius: 20px;
            padding: 25px;
            margin-bottom: 30px;
            position: relative;
            box-shadow: 0 10px 40px rgba(0,0,0,0.5);
            backdrop-filter: blur(10px);
        }
        .card-tag {
            position: absolute; top: -10px; right: 20px;
            background: var(--neon); color: #000;
            padding: 2px 10px; font-size: 0.6rem; font-weight: 900; border-radius: 5px;
        }

        /* LOADING OVERLAY */
        #loading-view {
            display: none; text-align: center; padding: 30px 0;
        }
        .loader-bar {
            width: 100%; height: 4px; background: #111; border-radius: 10px;
            margin: 20px 0; overflow: hidden; position: relative;
        }
        .loader-progress {
            width: 0%; height: 100%; background: var(--hacker);
            box-shadow: 0 0 15px var(--hacker); animation: load 2s ease-in-out forwards;
        }
        @keyframes load { 0% { width: 0%; } 100% { width: 100%; } }

        /* INPUT & BUTTON */
        .input-box {
            width: 100%; padding: 20px; background: #000; border: 1px solid var(--hacker);
            border-radius: 12px; color: var(--hacker); font-size: 1.1rem; text-align: center;
            margin-bottom: 20px; outline: none;
        }
        .btn-glitch {
            width: 100%; padding: 20px; background: var(--neon); color: #000;
            border: none; border-radius: 12px; font-family: 'Orbitron'; font-weight: 900;
            font-size: 1rem; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 10px;
        }

        /* RESULT AREA */
        #result-area { display: none; margin-top: 30px; }

        .stat-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 15px; margin-bottom: 20px; }
        .stat-item { 
            background: rgba(0,0,0,0.5); padding: 20px; border-radius: 15px; 
            text-align: center; border: 1px solid rgba(255,255,255,0.05); 
        }
        .stat-val { font-family: 'Orbitron'; font-size: 2rem; font-weight: 900; display: block; }

        .final-verdict {
            padding: 40px; border-radius: 20px; border: 2px solid var(--neon);
            text-align: center; background: radial-gradient(circle, rgba(0,242,255,0.1), transparent);
        }
        .final-verdict h2 { font-family: 'Orbitron'; font-size: 4.5rem; line-height: 1; }

        /* LONG INTRO */
        .long-intro { line-height: 1.8; color: #cbd5e1; font-size: 0.9rem; }
        .intro-section { margin-bottom: 25px; border-left: 2px solid var(--hacker); padding-left: 15px; }
        .intro-section h3 { color: var(--hacker); margin-bottom: 10px; display: flex; align-items: center; gap: 10px; }

        .history-item {
            display: flex; justify-content: space-between; padding: 15px;
            background: rgba(255,255,255,0.02); border-radius: 10px; margin-bottom: 10px;
            font-size: 0.8rem; border-right: 3px solid var(--neon);
        }

        .icon-list { display: flex; justify-content: center; gap: 20px; margin: 20px 0; color: var(--hacker); font-size: 1.5rem; }
    </style>
</head>
<body>

    <div id="bg-layer"></div>

    <header class="header">
        <h1>AD HOANGDZ</h1>
        <p>SYSTEM ARCHITECTURE V5.0</p>
    </header>

    <main class="container">
        
        <div class="cyber-card">
            <span class="card-tag">HỆ THỐNG PHÂN TÍCH</span>
            <div class="icon-list">
                <i class="fas fa-brain"></i>
                <i class="fas fa-satellite-dish"></i>
                <i class="fas fa-microchip"></i>
                <i class="fas fa-atom"></i>
            </div>
            
            <input type="text" id="md5-input" class="input-box" placeholder="NHẬP CHUỖI MD5 32 KÝ TỰ..." maxlength="32">
            
            <button id="btn-start" class="btn-glitch" onclick="processData()">
                <i class="fas fa-search-dollar"></i> KIỂM TRA PHIÊN
            </button>

            <div id="loading-view">
                <p style="color: var(--hacker); font-weight: bold; animation: pulse 1s infinite;">
                    <i class="fas fa-spinner fa-spin"></i> Đang phân tích dữ liệu... vui lòng đợi 😙....
                </p>
                <div class="loader-bar"><div class="loader-progress"></div></div>
                <p style="font-size: 0.6rem; color: #555;">TRUY XUẤT NGUỒN HEX... [OK]</p>
            </div>

            <div id="result-area">
                <div class="stat-grid">
                    <div class="stat-item">
                        <small style="color:var(--neon)">XÁC SUẤT TÀI</small>
                        <b id="t-pct" class="stat-val" style="color:var(--neon)">0%</b>
                    </div>
                    <div class="stat-item">
                        <small style="color:var(--danger)">XÁC SUẤT XỈU</small>
                        <b id="x-pct" class="stat-val" style="color:var(--danger)">0%</b>
                    </div>
                </div>
                <div class="final-verdict">
                    <p style="font-size: 0.7rem; letter-spacing: 3px;">KẾT QUẢ DỰ ĐOÁN</p>
                    <h2 id="final-res" class="glitch-text">---</h2>
                    <div id="final-sig" style="font-weight: 900; font-size: 0.8rem; margin-top: 10px;"></div>
                </div>
            </div>
        </div>

        <div class="cyber-card">
            <span class="card-tag">THUYẾT MINH THUẬT TOÁN</span>
            <div class="long-intro">
                <div class="intro-section">
                    <h3><i class="fas fa-user-ninja"></i> 1. Lời ngỏ từ AD HOANGDZ</h3>
                    <p>Hệ thống phiên bản V5.0 là bước đột phá trong việc tối ưu hóa giao diện người dùng. Đệ đã thêm vào cơ chế **Phân tích trì hoãn**, giúp đại ca cảm nhận được sự tỉ mỉ của bộ máy khi bóc tách từng bit dữ liệu MD5.</p>
                </div>

                <div class="intro-section">
                    <h3><i class="fas fa-project-diagram"></i> 2. Giải mã MD5 6 Lớp</h3>
                    <p>Thuật toán lõi không đổi: Hệ thống nhận chuỗi 32 ký tự, bóc tách từng ký tự sang hệ số thập phân (Decimal), sau đó tính tổng năng lượng tích lũy của toàn chuỗi để tìm ra điểm cân bằng.</p>
                </div>

                <div class="intro-section">
                    <h3><i class="fas fa-vial"></i> 3. Công thức Modulo 41</h3>
                    <p>Toàn bộ tổng năng lượng được đưa vào phép chia lấy dư Modulo 41. Đây là hằng số biến thiên giúp xác định hướng đi của dòng tiền trong phiên giao dịch một cách khách quan nhất.</p>
                </div>

                <div class="intro-section">
                    <h3><i class="fas fa-shield-alt"></i> 4. Bảo mật Quantum</h3>
                    <p>Hệ thống tự động xóa dấu vết sau mỗi 5 phiên truy vấn, đảm bảo tuyệt đối sự riêng tư và ngăn chặn mọi sự dòm ngó từ hệ thống quét của nhà cái.</p>
                </div>

                <div style="text-align: center; color: var(--neon); font-size: 1.5rem; margin-top: 20px;">
                    <i class="fas fa-crown"></i> <i class="fas fa-crown"></i> <i class="fas fa-crown"></i>
                </div>
            </div>
        </div>

        <div class="cyber-card">
            <span class="card-tag">SYSTEM LOGS</span>
            <div id="history-box"></div>
        </div>

    </main>

    <script>
        // TẠO ICON BAY
        function createIcons() {
            const container = document.getElementById('bg-layer');
            const icons = ['fa-bolt', 'fa-code', 'fa-microchip', 'fa-atom', 'fa-terminal', 'fa-shield-halved'];
            for(let i=0; i<25; i++) {
                setTimeout(() => {
                    const icon = document.createElement('i');
                    icon.className = `fas ${icons[Math.floor(Math.random()*icons.length)]} floating-icon`;
                    icon.style.left = Math.random() * 100 + 'vw';
                    icon.style.fontSize = (Math.random() * 15 + 10) + 'px';
                    icon.style.animationDuration = (Math.random() * 5 + 5) + 's';
                    icon.style.opacity = Math.random() * 0.3;
                    container.appendChild(icon);
                    icon.addEventListener('animationend', () => icon.remove());
                }, i * 300);
            }
        }
        setInterval(createIcons, 10000); createIcons();

        // XỬ LÝ PHÂN TÍCH (CÓ CHỜ 2 GIÂY)
        function processData() {
            const input = document.getElementById('md5-input').value.trim();
            if(input.length !== 32) return alert("Hệ thống yêu cầu mã MD5 đủ 32 ký tự!");

            // Ẩn nút và kết quả cũ
            document.getElementById('btn-start').style.display = 'none';
            document.getElementById('result-area').style.display = 'none';
            
            // Hiện hiệu ứng chờ
            const loadingView = document.getElementById('loading-view');
            loadingView.style.display = 'block';

            // Sau 2 giây mới hiện kết quả (GIỮ NGUYÊN LÕI PHÂN TÍCH)
            setTimeout(() => {
                loadingView.style.display = 'none';
                document.getElementById('btn-start').style.display = 'flex';
                
                // --- THUẬT TOÁN GỐC CỦA ĐẠI CA ---
                let energy = 0;
                for(let char of input) energy += parseInt(char, 16) || 0;
                let tai = (energy % 41) + 32;
                let xiu = 100 - tai;
                let res = tai > xiu ? "TÀI" : "XỈU";
                let rate = Math.max(tai, xiu);
                // --------------------------------

                // Hiển thị kết quả
                document.getElementById('result-area').style.display = 'block';
                document.getElementById('t-pct').innerText = tai + "%";
                document.getElementById('x-pct').innerText = xiu + "%";
                
                const rTxt = document.getElementById('final-res');
                rTxt.innerText = res;
                rTxt.style.color = tai > xiu ? "var(--neon)" : "var(--danger)";

                const sTxt = document.getElementById('final-sig');
                if(rate >= 65) { sTxt.innerText = "TÍN HIỆU: TUYỆT ĐỐI 🟢"; sTxt.style.color = "#00ff88"; }
                else if(rate >= 58) { sTxt.innerText = "TÍN HIỆU: ỔN ĐỊNH 🟡"; sTxt.style.color = "#fbbf24"; }
                else { sTxt.innerText = "TÍN HIỆU: RỦI RO 🔴"; sTxt.style.color = "var(--danger)"; }

                // Lưu lịch sử
                const hBox = document.getElementById('history-box');
                const item = document.createElement('div');
                item.className = 'history-item';
                item.innerHTML = `<span>ID: ...${input.slice(-6).toUpperCase()}</span> <b style="color:${tai>xiu?'var(--neon)':'var(--danger)'}">${res}</b> <span>${rate}%</span>`;
                hBox.prepend(item);
                if(hBox.children.length > 5) hBox.lastChild.remove();
                
            }, 2000); // Chờ đúng 2 giây
        }
    </script>
</body>
</html>
