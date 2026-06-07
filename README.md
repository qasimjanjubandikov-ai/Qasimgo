<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Qasimgo</title>

<style>
body{
    margin:0;
    font-family:Arial,sans-serif;
    background:#111;
    color:white;
    text-align:center;
}

header{
    background:#1c1c1c;
    padding:15px;
    display:flex;
    justify-content:center;
    gap:20px;
}

header a{
    color:white;
    text-decoration:none;
    font-size:18px;
    font-weight:bold;
}

.container{
    padding:20px;
}

img{
    width:250px;
    max-width:90%;
    border-radius:15px;
}

button{
    width:250px;
    padding:12px;
    margin:10px;
    border:none;
    border-radius:10px;
    cursor:pointer;
    font-size:16px;
}

.info-btn{
    background:#00b894;
    color:white;
}

.photo-btn{
    background:#0984e3;
    color:white;
}

.form-box{
    display:none;
    margin-top:20px;
}

input{
    width:90%;
    max-width:300px;
    padding:10px;
    margin:5px;
    border-radius:8px;
    border:none;
}
</style>
</head>

<body>

<header>
<a href="https://t.me/Qasimjan_jubandikov" target="_blank">
📢 Telegram
</a>

<a href="https://instagram.com/jubandikov.18" target="_blank">
📸 Instagram
</a>
</header>

<div class="container">

<h1>Qasimgo</h1>

<img src="https://picsum.photos/400/300" alt="Rasm">

<br>

<button class="info-btn" onclick="showForm()">
Ma'lumot yuborish
</button>

<button class="photo-btn" onclick="showUpload()">
Rasm yuborish
</button>

<div class="form-box" id="infoForm">
<input type="text" placeholder="Ism"><br>
<input type="text" placeholder="Familiya"><br>
<input type="tel" placeholder="Telefon raqam"><br>
<input type="text" placeholder="Instagram akkaunt"><br>
<button>Yuborish</button>
</div>

<div class="form-box" id="uploadForm">
<input type="file" accept="image/*"><br>
<button>Rasmni yuborish</button>
</div>

</div>

<script>
function showForm(){
    document.getElementById("infoForm").style.display="block";
    document.getElementById("uploadForm").style.display="none";
}

function showUpload(){
    document.getElementById("uploadForm").style.display="block";
    document.getElementById("infoForm").style.display="none";
}
</script>

</body>
</html>
