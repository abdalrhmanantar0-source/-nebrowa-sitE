index.html  
  
<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Nebrowa International Compound</title>  
  
<style>  
    body {  
        margin: 0;  
        font-family: Arial, sans-serif;  
        text-align: center;  
        color: white;  
        background: url("https://images.unsplash.com/photo-1500595046743-cd271d694d30") no-repeat center center/cover;  
        height: 100vh;  
        display: flex;  
        justify-content: center;  
        align-items: center;  
    }  
  
    .container {  
        background: rgba(0, 0, 0, 0.5);  
        padding: 30px;  
        border-radius: 15px;  
    }  
  
    h1 {  
        font-size: 40px;  
        margin-bottom: 10px;  
    }  
  
    h2 {  
        margin-top: 10px;  
        color: #ffd700;  
    }  
  
    button {  
        margin-top: 20px;  
        padding: 15px 25px;  
        font-size: 18px;  
        border: none;  
        border-radius: 10px;  
        background-color: #28a745;  
        color: white;  
        cursor: pointer;  
        transition: 0.3s;  
    }  
  
    button:hover {  
        background-color: #218838;  
    }  
  
    #welcomeText {  
        margin-top: 20px;  
        font-size: 24px;  
        display: none;  
    }  
</style>  
</head>  
  
<body>  
  
<div class="container">  
    <h1>Nebrowa International Compound</h1>  
    <p>Thank you dad for this place ❤️</p>  
  
    <button onclick="playCow()">Click here 🐄</button>  
  
    <div id="welcomeText">اهلا في نبروة</div>  
</div>  
  
<audio id="cowSound" src="https://www.fesliyanstudios.com/play-mp3/387"></audio>  
  
<script>  
function playCow() {  
    document.getElementById("cowSound").play();  
    document.getElementById("welcomeText").style.display = "block";  
}  
</script>  
  
</body>  
</html>  
