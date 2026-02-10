#   
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Jill 💘</title>  
  <style>  
    body {  
      margin: 0;  
      font-family: Arial, sans-serif;  
      background: linear-gradient(to bottom right, #ff4d6d, #ffb3c6);  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      height: 100vh;  
      text-align: center;  
      color: white;  
    }  
  
    .card {  
      background: rgba(255, 255, 255, 0.15);  
      padding: 40px;  
      border-radius: 20px;  
      box-shadow: 0px 10px 30px rgba(0,0,0,0.25);  
      max-width: 500px;  
      width: 90%;  
    }  
  
    h1 {  
      font-size: 2.5rem;  
      margin-bottom: 15px;  
    }  
  
    p {  
      font-size: 1.2rem;  
      margin-bottom: 25px;  
    }  
  
    .buttons {  
      display: flex;  
      justify-content: center;  
      gap: 20px;  
      flex-wrap: wrap;  
    }  
  
    button {  
      font-size: 1.2rem;  
      padding: 12px 25px;  
      border: none;  
      border-radius: 12px;  
      cursor: pointer;  
      transition: 0.2s;  
    }  
  
    #yesBtn {  
      background: #00c853;  
      color: white;  
    }  
  
    #yesBtn:hover {  
      background: #00e676;  
      transform: scale(1.05);  
    }  
  
    #noBtn {  
      background: #d50000;  
      color: white;  
      position: relative;  
    }  
  
    #message {  
      margin-top: 25px;  
      font-size: 1.5rem;  
      font-weight: bold;  
      display: none;  
    }  
  </style>  
</head>  
<body>  
  
  <div class="card">  
    <h1>Jill 💘</h1>  
    <p>Will you be my Valentine?</p>  
  
    <div class="buttons">  
      <button id="yesBtn">Yes 💕</button>  
      <button id="noBtn">No 😭</button>  
    </div>  
  
    <div id="message">LETS GOOOO 💘💘💘</div>  
  </div>  
  
  <script>  
    const noBtn = document.getElementById("noBtn");  
    const yesBtn = document.getElementById("yesBtn");  
    const message = document.getElementById("message");  
  
    noBtn.addEventListener("mouseover", () => {  
      const x = Math.random() * (window.innerWidth - noBtn.offsetWidth);  
      const y = Math.random() * (window.innerHeight - noBtn.offsetHeight);  
  
      noBtn.style.position = "absolute";  
      noBtn.style.left = `${x}px`;  
      noBtn.style.top = `${y}px`;  
    });  
  
    yesBtn.addEventListener("click", () => {  
      message.style.display = "block";  
    });  
  </script>  
  
</body>  
</html>  
