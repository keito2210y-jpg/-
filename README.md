<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>韓国語単語クイズ</title>
  <style>
    body {
      font-family: 'Helvetica Neue', Arial, sans-serif;
      background-color: #f0f4f8;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }
    .card {
      background: #ffffff;
      padding: 30px;
      border-radius: 16px;
      box-shadow: 0 10px 25px rgba(0,0,0,0.08);
      width: 100%;
      max-width: 400px;
      text-align: center;
    }
    h1 {
      font-size: 1.2rem;
      color: #666;
      margin-bottom: 20px;
    }
    .korean {
      font-size: 3rem;
      font-weight: bold;
      color: #333;
      margin: 20px 0;
    }
    .options {
      display: flex;
      flex-direction: column;
      gap: 12px;
      margin-top: 20px;
    }
    button {
      background-color: #f7fafc;
      border: 2px solid #e2e8f0;
      padding: 12px;
      border-radius: 8px;
      font-size: 1rem;
      cursor: pointer;
      transition: all 0.2s ease;
    }
    button:hover {
      background-color: #ebf8ff;
      border-color: #3182ce;
    }
    .result {
      margin-top: 20px;
      font-size: 1.1rem;
      font-weight: bold;
      height: 24px;
    }
    .correct { color: #38a169; }
    .wrong { color: #e53e3e; }
    .next-btn {
      margin-top: 15px;
      background-color: #3182ce;
      color: white;
      border: none;
      width: 100%;
      display: none;
    }
    .next-btn:hover { background-color: #2b6cb0; }
  </style>
</head>
<body>

<div class="card">
  <h1>🇰🇷 韓国語 単語クイズ</h1>
  <div class="korean" id="word">가다</div>
  
  <div class="options" id="options"></div>
  <div class="result" id="result"></div>
  <button class="next-btn" id="next-btn" onclick="nextQuestion()">次の問題へ</button>
</div>

<script>
  const quizData = [
    { word: "안녕하세요", options: ["こんにちは", "ありがとう", "さようなら"], answer: 0 },
    { word: "감사합니다", options: ["ごめんなさい", "ありがとう", "おいしいです"], answer: 1 },
    { word: "맛있어요", options: ["楽しいです", "かわいいです", "おいしいです"], answer: 2 },
    { word: "가다", options: ["行く", "来る", "見る"], answer: 0 },
    { word: "사랑해요", options: ["会いたいです", "愛しています", "うれしいです"], answer: 1 }
  ];

  let currentIdx = 0;

  function loadQuestion() {
    const q = quizData[currentIdx];
    document.getElementById("word").innerText = q.word;
    document.getElementById("result").innerText = "";
    document.getElementById("result").className = "result";
    document.getElementById("next-btn").style.display = "none";

    const optionsContainer = document.getElementById("options");
    optionsContainer.innerHTML = "";

    q.options.forEach((opt, idx) => {
      const btn = document.createElement("button");
      btn.innerText = opt;
      btn.onclick = () => checkAnswer(idx);
      optionsContainer.appendChild(btn);
    });
  }

  function checkAnswer(selectedIdx) {
    const q = quizData[currentIdx];
    const resultDiv = document.getElementById("result");
    const optionButtons = document.getElementById("options").querySelectorAll("button");

    optionButtons.forEach(btn => btn.disabled = true);

    if (selectedIdx === q.answer) {
      resultDiv.innerText = "⭕️ 正解！";
      resultDiv.className = "result correct";
    } else {
      resultDiv.innerText = `❌ 不正解... (正解: ${q.options[q.answer]})`;
      resultDiv.className = "result wrong";
    }

    document.getElementById("next-btn").style.display = "block";
  }

  function nextQuestion() {
    currentIdx = (currentIdx + 1) % quizData.length;
    loadQuestion();
  }

  loadQuestion();
</script>

</body>
</html>

