<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lời Xin Lỗi Chân Thành ❤️</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            background: linear-gradient(135deg, #ffe5ec, #ffb3c6);
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            overflow: hidden;
            text-align: center;
        }
        .container {
            background: white;
            padding: 40px 30px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
            max-width: 420px;
            width: 90%;
            position: relative;
            transition: all 0.3s ease;
        }
        h1 {
            color: #ff4d6d;
            font-size: 24px;
            margin-bottom: 30px;
            line-height: 1.6;
            font-weight: 600;
        }
        .btn-group {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-top: 30px;
            height: 50px;
            position: relative;
        }
        button {
            padding: 12px 35px;
            font-size: 16px;
            font-weight: bold;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            transition: all 0.15s ease;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }
        #yesBtn {
            background-color: #ff4d6d;
            color: white;
        }
        #yesBtn:hover {
            background-color: #ff758f;
            transform: scale(1.1);
        }
        #noBtn {
            background-color: #6c757d;
            color: white;
            position: absolute;
            left: 55%;
        }
        .heart {
            color: #ff4d6d;
            position: fixed;
            top: -20px;
            pointer-events: none;
            animation: fall linear forwards;
        }
        @keyframes fall {
            to {
                transform: translateY(105vh) rotate(360deg);
            }
        }
    </style>
</head>
<body>

    <div class="container" id="box">
        <h1 id="message">Choa anh xin lỗi bé yêu nhiều nha ❤️</h1>
        <div class="btn-group">
            <button id="yesBtn" onclick="accepted()">Đồng ý</button>
            <button id="noBtn" onmouseover="moveButton()" onclick="moveButton()">Từ chối</button>
        </div>
    </div>

    <script>
        // Hàm làm nút Từ chối tự nhảy khi chạm vào
        function moveButton() {
            const noBtn = document.getElementById('noBtn');
            
            // Tính toán vị trí ngẫu nhiên trong màn hình
            const x = Math.random() * (window.innerWidth - noBtn.offsetWidth - 40);
            const y = Math.random() * (window.innerHeight - noBtn.offsetHeight - 40);
            
            noBtn.style.position = 'fixed';
            noBtn.style.left = x + 'px';
            noBtn.style.top = y + 'px';
        }

        // Hàm xử lý khi bấm Đồng ý
        function accepted() {
            const box = document.getElementById('box');
            box.innerHTML = `
                <h1 style="color: #ff4d6d; font-size: 26px; margin-bottom: 15px;">Yêu bé nhất trên đời! 🥰</h1>
                <p style="font-size: 16px; color: #555; line-height: 1.5;">Anh hứa từ giờ sẽ không làm bé buồn, không làm bé giận nữa đâu. Moa moa! 💋</p>
                <div style="font-size: 40px; margin-top: 15px;">🎉❤️✨</div>
            `;
            
            // Tạo hiệu ứng tim rơi liên tục
            setInterval(createHeart, 200);
        }

        // Tạo hiệu ứng tim rơi lãng mạn
        function createHeart() {
            const heart = document.createElement('div');
            heart.classList.add('heart');
            heart.innerHTML = '❤️';
            heart.style.left = Math.random() * 100 + 'vw';
            heart.style.fontSize = Math.random() * 15 + 15 + 'px';
            heart.style.animationDuration = Math.random() * 2 + 2 + 's';
            heart.style.opacity = Math.random() * 0.5 + 0.5;
            
            document.body.appendChild(heart);
            
            setTimeout(() => {
                heart.remove();
            }, 4000);
        }
    </script>
</body>
</html>
