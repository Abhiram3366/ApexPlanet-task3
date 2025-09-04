# ApexPlanet-task3
Advanced styling and javascript 
# HTML
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Advanced Styling and JavaScript</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <!-- Header -->
  <header>
    <h1>Advanced Styling and JavaScript</h1>
  </header>

  <!-- Task 1: Responsive Design -->
  <section class="container">
    <h2>Task 1: Responsive Design</h2>
    <div class="box">Box 1</div>
    <div class="box">Box 2</div>
    <div class="box">Box 3</div>
  </section>

  <!-- Task 2: Interactive Quiz -->
  <section class="quiz-container">
    <h2>Task 2: Quiz App</h2>
    <h3 id="question">Question will appear here</h3>
    <div id="answers"></div>
    <button onclick="nextQuestion()">Next</button>
  </section>

  <!-- Task 3: Weather API -->
  <section class="weather">
    <h2>Task 3: Weather App</h2>
    <input type="text" id="city" placeholder="Enter city">
    <button onclick="getWeather()">Get Weather</button>
    <div id="result"></div>
  </section>

  <script src="script.js"></script>
</body>
</html>
# CSS
/* General Styles */
body {
  font-family: Arial, sans-serif;
  margin: 0;
  padding: 0;
  text-align: center;
}
header {
  background: #4CAF50;
  color: white;
  padding: 20px;
  font-size: 24px;
}
section {
  margin: 20px;
  padding: 20px;
  border: 1px solid #ccc;
  border-radius: 10px;
}

/* Task 1: Responsive Design */
.container {
  display: flex;
  gap: 20px;
  flex-wrap: wrap;
  justify-content: center;
}
.box {
  background: #ddd;
  padding: 30px;
  width: 30%;
  font-size: 18px;
}
/* Tablet */
@media (max-width: 768px) {
  .box {
    width: 45%;
    font-size: 16px;
  }
}
/* Mobile */
@media (max-width: 480px) {
  .box {
    width: 100%;
    font-size: 14px;
  }
  header {
    font-size: 18px;
  }
}

/* Task 2: Quiz */
.quiz-container {
  max-width: 500px;
  margin: auto;
  background: #f4f4f4;
  padding: 20px;
  border-radius: 10px;
}
button {
  margin: 10px;
  padding: 10px 20px;
  cursor: pointer;
}

/* Task 3: Weather */
.weather input, 
.weather button {
  padding: 10px;
  margin: 10px;
}
#result {
  margin-top: 20px;
  font-size: 18px;
}
# Js
/* ----------------- Task 2: Quiz ----------------- */
const quizData = [
  {
    question: "What does HTML stand for?",
    options: ["Hyper Text Markup Language", "Hot Mail", "How to Make Lasagna"],
    answer: "Hyper Text Markup Language"
  },
  {
    question: "Which language is used for styling web pages?",
    options: ["HTML", "JQuery", "CSS"],
    answer: "CSS"
  },
  {
    question: "Which is not a JavaScript Framework?",
    options: ["React", "Vue", "Python"],
    answer: "Python"
  }
];

let currentIndex = 0;
let score = 0;

function loadQuestion() {
  const q = quizData[currentIndex];
  document.getElementById("question").innerText = q.question;
  const answersDiv = document.getElementById("answers");
  answersDiv.innerHTML = "";
  q.options.forEach(option => {
    const btn = document.createElement("button");
    btn.innerText = option;
    btn.onclick = () => checkAnswer(option);
    answersDiv.appendChild(btn);
  });
}

function checkAnswer(selected) {
  if (selected === quizData[currentIndex].answer) {
    score++;
    alert("Correct!");
  } else {
    alert("Wrong!");
  }
}

function nextQuestion() {
  currentIndex++;
  if (currentIndex < quizData.length) {
    loadQuestion();
  } else {
    document.querySelector(".quiz-container").innerHTML =
      `<h2>You scored ${score} out of ${quizData.length}</h2>`;
  }
}
loadQuestion();

/* ----------------- Task 3: Weather API ----------------- */
async function getWeather() {
  const city = document.getElementById("city").value;
  const apiKey = "YOUR_API_KEY"; // Replace with OpenWeatherMap API key
  const url = `https://api.openweathermap.org/data/2.5/weather?q=${city}&appid=${apiKey}&units=metric`;

  try {
    const response = await fetch(url);
    const data = await response.json();

    if (data.cod === 200) {
      document.getElementById("result").innerHTML = `
        <h3>${data.name}, ${data.sys.country}</h3>
        <p>Temperature: ${data.main.temp}°C</p>
        <p>Weather: ${data.weather[0].description}</p>
      `;
    } else {
      document.getElementById("result").innerText = "City not found!";
    }
  } catch (error) {
    document.getElementById("result").innerText = "Error fetching data!";
  }
}
