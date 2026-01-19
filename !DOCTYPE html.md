<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<title>I’m Sorry Saivi</title>  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
  
<style>  
    body {  
        margin: 0;  
        font-family: 'Segoe UI', sans-serif;  
        background: linear-gradient(135deg, #ffdde1, #ee9ca7);  
        display: flex;  
        justify-content: center;  
        align-items: center;  
        height: 100vh;  
        text-align: center;  
    }  
  
    .card {  
        background: white;  
        padding: 30px;  
        border-radius: 20px;  
        max-width: 360px;  
        box-shadow: 0 10px 25px rgba(0,0,0,0.2);  
        animation: fadeIn 1.5s ease;  
    }  
  
    h1 {  
        color: #e63946;  
    }  
  
    p {  
        font-size: 16px;  
        line-height: 1.6;  
        color: #333;  
    }  
  
    .heart {  
        font-size: 42px;  
        animation: beat 1.2s infinite;  
    }  
  
    .buttons {  
        margin-top: 20px;  
        position: relative;  
        height: 60px;  
    }  
  
    button {  
        padding: 10px 22px;  
        border: none;  
        border-radius: 25px;  
        font-size: 16px;  
        cursor: pointer;  
        position: absolute;  
    }  
  
    .yes {  
        background: #e63946;  
        color: white;  
        left: 20%;  
    }  
  
    .no {  
        background: #ddd;  
        color: #333;  
        right: 20%;  
    }  
  
    @keyframes beat {  
        0%, 100% { transform: scale(1); }  
        50% { transform: scale(1.2); }  
    }  
  
    @keyframes fadeIn {  
        from { opacity: 0; transform: translateY(20px); }  
        to { opacity: 1; transform: translateY(0); }  
    }  
</style>  
</head>  
  
<body>  
  
<div class="card" id="page1">  
    <div class="heart">❤️</div>  
    <h1>I’m Really Sorry, Saivi</h1>  
    <p>  
        I never meant to hurt you or upset you.<br>  
        If I did, I truly regret it.<br><br>  
        You genuinely matter to me.  
    </p>  
  
    <p><strong>Can you forgive me?</strong></p>  
  
    <div class="buttons">  
        <button class="yes" onclick="showFinal()">Yes 💖</button>  
        <button class="no" onmouseover="moveButton()">No 💔</button>  
    </div>  
</div>  
  
<div class="card" id="page2" style="display:none;">  
    <div class="heart">💖</div>  
    <h1>Thank You, Saivi</h1>  
    <p>  
        This truly means a lot to me.<br><br>  
        I promise to be more careful,  
        more understanding, and more respectful  
        of your feelings.  
    </p>  
  
    <p style="margin-top:20px;">  
        — <strong>Drishya</strong>  
    </p>  
</div>  
  
<script>  
    function moveButton() {  
        const noBtn = document.querySelector('.no');  
        const x = Math.random() * 200 - 100;  
        const y = Math.random() * 40 - 20;  
        noBtn.style.transform = `translate(${x}px, ${y}px)`;  
    }  
  
    function showFinal() {  
        document.getElementById('page1').style.display = 'none';  
        document.getElementById('page2').style.display = 'block';  
    }  
</script>  
  
</body>  
</html>  
