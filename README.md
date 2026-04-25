# Amar.-Dz
مرحبا بكم الموقع يتيح التعرف على  جغرافيا الجزائر 
<!DOCTYPE html>
<html lang="ar">
<head>
<meta charset="UTF-8">
<title>𝒁𝑮♕𝑨𝑴𝑨𝑹 | موقع عمار الجزائري</title>

<style>
body {
    margin: 0;
    font-family: Arial;
    background: linear-gradient(135deg, #000, #0f2027, #2c5364);
    color: white;
    text-align: center;
}

/* العنوان */
h1 {
    font-size: 35px;
    margin-top: 20px;
    color: gold;
}

/* البحث */
input {
    padding: 10px;
    width: 250px;
    border-radius: 10px;
    border: none;
    outline: none;
}

/* زر */
button {
    padding: 10px 15px;
    border: none;
    background: gold;
    color: black;
    border-radius: 10px;
    cursor: pointer;
    margin-left: 5px;
}

/* الخريطة */
.map {
    margin-top: 30px;
}

.map img {
    width: 300px;
    cursor: pointer;
    border-radius: 20px;
    transition: 0.3s;
}

.map img:hover {
    transform: scale(1.05);
}

/* نتيجة */
#result {
    margin-top: 30px;
    padding: 20px;
}

/* Popup */
.popup {
    position: fixed;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(0,0,0,0.8);
    display: flex;
    justify-content: center;
    align-items: center;
}

.popup-content {
    background: #111;
    padding: 20px;
    border-radius: 15px;
}

.star {
    font-size: 25px;
    cursor: pointer;
}
</style>

</head>

<body>

<h1>𝒁𝑮♕𝑨𝑴𝑨𝑹 🇩🇿</h1>

<input type="text" id="wilayaInput" placeholder="ادخل اسم او رقم الولاية">
<button onclick="searchWilaya()">بحث</button>

<div class="map">
    <img src="https://upload.wikimedia.org/wikipedia/commons/5/59/Algeria_location_map.svg" onclick="alert('اضغط مستقبلا على ولاية مباشرة 😉')">
</div>

<div id="result"></div>

<!-- Popup تقييم -->
<div class="popup" id="popup">
    <div class="popup-content">
        <h2>قيم الموقع ⭐</h2>
        <span class="star" onclick="rate(1)">⭐</span>
        <span class="star" onclick="rate(2)">⭐</span>
        <span class="star" onclick="rate(3)">⭐</span>
        <span class="star" onclick="rate(4)">⭐</span>
        <span class="star" onclick="rate(5)">⭐</span>
    </div>
</div>

<script>

// بيانات بسيطة (تقدر توسعها)
const wilayas = {
    "16": {
        name: "الجزائر",
        population: "3 مليون",
        culture: "عاصمة ثقافية",
        advantages: "اقتصاد قوي"
    },
    "31": {
        name: "وهران",
        population: "1.5 مليون",
        culture: "موسيقى الراي",
        advantages: "سياحة بحرية"
    }
};

function searchWilaya() {
    let input = document.getElementById("wilayaInput").value;
    let result = document.getElementById("result");

    let data = wilayas[input];

    if (data) {
        result.innerHTML = `
        <h2>${data.name}</h2>
        <p>👥 السكان: ${data.population}</p>
        <p>🎭 الثقافة: ${data.culture}</p>
        <p>⭐ الامتيازات: ${data.advantages}</p>
        `;
    } else {
        result.innerHTML = "❌ الولاية غير موجودة";
    }
}

function rate(stars) {
    alert("شكرا على تقييمك: " + stars + " ⭐");
    document.getElementById("popup").style.display = "none";
}

</script>

</body>
</html>
