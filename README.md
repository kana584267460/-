# -
英単語
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>英単語マスター</title>
<style>
  body { font-family: sans-serif; padding: 20px; max-width: 600px; margin: 0 auto; background: #f9f9f9; }
  .card { background: #fff; padding: 20px; border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
  .word-header { display: flex; align-items: center; gap: 10px; margin-bottom: 15px; }
  .word { font-size: 28px; font-weight: bold; }
  .btn-audio { background: #e0e0e0; border: none; border-radius: 50%; width: 40px; height: 40px; cursor: pointer; font-size: 18px; }
  .options-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 10px; margin-bottom: 20px; max-height: 250px; overflow-y: auto; padding-right: 5px; }
  .option-btn { padding: 10px; border: 1px solid #ccc; background: #f0f0f0; border-radius: 6px; cursor: pointer; text-align: left; }
  .option-btn.selected { background: #d0e8ff; border-color: #007bff; }
  .action-btn { width: 100%; padding: 12px; background: #007bff; color: white; border: none; border-radius: 6px; font-size: 16px; cursor: pointer; }
  .result { margin-top: 15px; font-weight: bold; padding: 10px; border-radius: 6px; }
  .result.correct { background: #d4edda; color: #155724; }
  .result.wrong { background: #f8d7da; color: #721c24; }
  .mode-switch { margin-bottom: 15px; display: flex; gap: 10px; }
  .mode-btn { flex: 1; padding: 8px; border: 1px solid #007bff; background: #fff; color: #007bff; border-radius: 6px; cursor: pointer; }
  .mode-btn.active { background: #007bff; color: #fff; }
</style>
</head>
<body>

<div class="card">
  <div class="mode-switch">
    <button class="mode-btn active" id="btn-all" onclick="setMode('all')">通常モード</button>
    <button class="mode-btn" id="btn-review" onclick="setMode('review')">復習モード (<span id="review-count">0</span>)</button>
  </div>

  <div id="quiz-container">
    <div class="word-header">
      <span class="word" id="target-word">---</span>
      <button class="btn-audio" onclick="playAudio()">🔊</button>
    </div>

    <p style="font-size:14px; color:#666;">意味をすべて選択してください：</p>
    <div class="options-grid" id="options-grid"></div>

    <button class="action-btn" id="submit-btn" onclick="checkAnswer()">回答する</button>
    <div id="result-message" class="result" style="display:none;"></div>
  </div>
</div>

<script>
// サンプルデータ（頻出度順の解説付き意味）
const masterWords = [
  { id: 1, word: "get", meanings: ["〜を得る・受け取る (頻出)", "〜になる (頻出)", "〜を理解する (よく使う)", "到着する (よく使う)"] },
  { id: 2, word: "run", meanings: ["走る (頻出)", "（会社・事業を）経営する (よく使う)", "（機械が）作動する (たまに使う)"] },
  { id: 3, word: "book", meanings: ["本 (頻出)", "〜を予約する (よく使う)"] },
  { id: 4, word: "break", meanings: ["壊す (頻出)", "休憩 (よく使う)", "（法律などを）破る (よく使う)"] }
];

// ダミー選択肢（選択肢を数十個規模にするためのプール）
const dummyMeanings = [
  "作る", "話す", "与える", "見る", "行く", "来る", "思う", "知る", "持つ", "使う",
  "買う", "売る", "書く", "読む", "食べる", "飲む", "開ける", "閉める", "呼ぶ", "待つ",
  "歩く", "飛ぶ", "泳ぐ", "助ける", "愛する", "探す", "教える", "学ぶ", "始める", "終わる"
];

let currentWord = null;
let selectedMeanings = new Set();
let reviewList = JSON.parse(localStorage.getItem('reviewList') || '[]');
let currentMode = 'all';

function updateReviewCount() {
  document.getElementById('review-count').innerText = reviewList.length;
}

function setMode(mode) {
  currentMode = mode;
  document.getElementById('btn-all').classList.toggle('active', mode === 'all');
  document.getElementById('btn-review').classList.toggle('active', mode === 'review');
  nextQuestion();
}

function playAudio() {
  if (!currentWord) return;
  const uttr = new SpeechSynthesisUtterance(currentWord.word);
  uttr.lang = 'en-US'; // アメリカ英語に指定
  speechSynthesis.speak(uttr);
}

function loadQuestion() {
  selectedMeanings.clear();
  document.getElementById('result-message').style.display = 'none';
  
  let source = currentMode === 'all' ? masterWords : masterWords.filter(w => reviewList.includes(w.id));
  
  if (source.length === 0) {
    document.getElementById('quiz-container').innerHTML = "<p>復習する単語がありません！</p>";
    return;
  }

  currentWord = source[Math.floor(Math.random() * source.length)];
  document.getElementById('target-word').innerText = currentWord.word;
  playAudio();

  // 選択肢の作成（正解の意味 ＋ ダミー意味を混ぜてシャッフル）
  let pool = [...currentWord.meanings];
  let shuffledDummies = [...dummyMeanings].sort(() => 0.5 - Math.random());
  
  // 総選択肢数を調整（ここでは20個）
  while (pool.length < 20) {
    let dummy = shuffledDummies.pop();
    if (!pool.includes(dummy)) pool.push(dummy);
  }
  pool.sort(() => 0.5 - Math.random());

  // UI描画
  const grid = document.getElementById('options-grid');
  grid.innerHTML = '';
  pool.forEach(meaning => {
    const btn = document.createElement('div');
    btn.className = 'option-btn';
    btn.innerText = meaning;
    btn.onclick = () => {
      if (selectedMeanings.has(meaning)) {
        selectedMeanings.delete(meaning);
        btn.classList.remove('selected');
      } else {
        selectedMeanings.add(meaning);
        btn.classList.add('selected');
      }
    };
    grid.appendChild(btn);
  });

  const submitBtn = document.getElementById('submit-btn');
  submitBtn.innerText = "回答する";
  submitBtn.onclick = checkAnswer;
}

function checkAnswer() {
  const correctSet = new Set(currentWord.meanings);
  let isCorrect = selectedMeanings.size === correctSet.size && 
                    [...selectedMeanings].every(m => correctSet.has(m));

  const resultDiv = document.getElementById('result-message');
  resultDiv.style.display = 'block';

  if (isCorrect) {
    resultDiv.className = 'result correct';
    resultDiv.innerText = '正解です！';
    // 復習リストから削除
    reviewList = reviewList.filter(id => id !== currentWord.id);
  } else {
    resultDiv.className = 'result wrong';
    resultDiv.innerText = `不正解... 正解は: ${currentWord.meanings.join(', ')}`;
    // 復習リストに追加
    if (!reviewList.includes(currentWord.id)) {
      reviewList.push(currentWord.id);
    }
  }

  localStorage.setItem('reviewList', JSON.stringify(reviewList));
  updateReviewCount();

  const submitBtn = document.getElementById('submit-btn');
  submitBtn.innerText = "次の問題へ";
  submitBtn.onclick = loadQuestion;
}

updateReviewCount();
loadQuestion();
</script>
</body>
</html>
