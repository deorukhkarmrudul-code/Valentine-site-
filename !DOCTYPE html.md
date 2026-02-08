<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <title>Be My Valentine 💘</title>  
  <style>  
    body {  
      margin: 0;  
      padding: 0;  
      font-family: 'Comic Sans MS', cursive, sans-serif;  
      background: linear-gradient(135deg, #ff758c, #ff7eb3);  
      height: 100vh;  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      text-align: center;  
      color: white;  
      overflow: hidden;  
    }  
  
    .card {  
      background: rgba(255, 255, 255, 0.15);  
      padding: 40px;  
      border-radius: 20px;  
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);  
      backdrop-filter: blur(8px);  
    }  
  
    h1 {  
      font-size: 2.5rem;  
      margin-bottom: 10px;  
    }  
  
    p {  
      font-size: 1.2rem;  
      margin-bottom: 30px;  
    }  
  
    button {  
      padding: 12px 25px;  
      font-size: 1.1rem;  
      border: none;  
      border-radius: 30px;  
      cursor: pointer;  
      margin: 10px;  
      transition: all 0.2s ease;  
    }  
  
    #yesBtn {  
      background: #ff2e63;  
      color: white;  
    }  
  
    #noBtn {  
      background: white;  
      color: #ff2e63;  
      position: absolute;  
    }  
  
    .heart {  
      position: fixed;  
      bottom: -20px;  
      font-size: 24px;  
      animation: floatUp 5s linear infinite;  
      opacity: 0.8;  
    }  
  
    @keyframes floatUp {  
      0% {  
        transform: translateY(0) translateX(0);  
        opacity: 1;  
      }  
      100% {  
        transform: translateY(-110vh) translateX(50px);  
        opacity: 0;  
      }  
    }  
  </style>  
</head>  
<body>  
  
  <div class="card">  
    <h1>Hey ❤️</h1>  
    <p>Will you be my Valentine? 💘</p>  
    <button id="yesBtn">Yes 😍</button>  
    <button id="noBtn">No 🙈</button>  
  </div>  
  
  <script>  
    const noBtn = document.getElementById("noBtn");  
    const yesBtn = document.getElementById("yesBtn");  
  
    noBtn.addEventListener("mouseover", () => {  
      const x = Math.random() * (window.innerWidth - 100);  
      const y = Math.random() * (window.innerHeight - 50);  
      noBtn.style.left = x + "px";  
      noBtn.style.top = y + "px";  
    });  
  
    yesBtn.addEventListener("click", () => {  
      document.body.innerHTML = `  
        <div class="card">  
          <h1>Yayyyy! 😍💖</h1>  
          <p>You just made my day!    
          Happy Valentine’s! 💐</p>  
          <h2>💘💘💘</h2>  
        </div>  
      `;  
    });  
  
    // Floating hearts  
    setInterval(() => {  
      const heart = document.createElement("div");  
      heart.classList.add("heart");  
      heart.innerHTML = "❤️";  
      heart.style.left = Math.random() * 100 + "vw";  
      heart.style.animationDuration = (3 + Math.random() * 3) + "s";  
      document.body.appendChild(heart);  
  
      setTimeout(() => {  
        heart.remove();  
      }, 6000);  
    }, 400);  
  </script>  
  
</body>  
</html>  
