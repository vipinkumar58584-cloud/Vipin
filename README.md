# Vipin<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>For Shalini ❤️</title>
    <style>
        body {
            margin: 0;
            height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff758c, #ff7eb3);
            font-family: 'Segoe UI', sans-serif;
            color: white;
            text-align: center;
        }

        .card {
            background: rgba(255, 255, 255, 0.15);
            padding: 35px;
            border-radius: 25px;
            box-shadow: 0 20px 40px rgba(0,0,0,0.25);
            width: 320px;
        }

        .photo {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid white;
            margin-bottom: 15px;
        }

        h1 {
            font-size: 2.3em;
            margin: 10px 0;
        }

        p {
            font-size: 1.1em;
        }

        button {
            margin: 15px 10px 0;
            padding: 12px 28px;
            font-size: 1.05em;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            transition: 0.3s;
        }

        #yes {
            background-color: #ff4d6d;
            color: white;
        }

        #yes:hover {
            background-color: #ff1e4d;
        }

        #no {
            background-color: white;
            color: #ff4d6d;
            position: absolute;
        }
    </style>
</head>
<body>

    <div class="card">
        <img src="shalini.jpg" alt="Shalini ❤️" class="photo">

        <h1>Shalini ❤️</h1>

        <p>
            Every smile of yours makes my day brighter ✨  
        </p>

        <p><strong>Will you be my Valentine? 💌</strong></p>

        <button id="yes" onclick="yesClicked()">Yes 💖</button>
        <button id="no" onmouseover="moveNo()">No 🙈</button>
    </div>

    <script>
        function yesClicked() {
            document.body.innerHTML = `
                <div style="
                    height:100vh;
                    display:flex;
                    justify-content:center;
                    align-items:center;
                    flex-direction:column;
                    background:linear-gradient(135deg,#ff758c,#ff7eb3);
                    color:white;
                    font-family:Segoe UI;
                    text-align:center;">
                    <h1>Yayyyy!!! 😍❤️</h1>
                    <p>You just made my heart skip a beat 💕</p>
                    <p>Happy Valentine’s Day, Shalini 🌹</p>
                </div>
            `;
        }

        function moveNo() {
            const noBtn = document.getElementById("no");
            const x = Math.random() * (window.innerWidth - 120);
            const y = Math.random() * (window.innerHeight - 60);
            noBtn.style.left = x + "px";
            noBtn.style.top = y + "px";
        }
    </script>

</body>
</html>
