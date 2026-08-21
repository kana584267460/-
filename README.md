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
// ターゲット1900レベルの単語データ（ヒント文字列をすべて削除済み）
const masterWords = [
  { id: 1, word: "get", meanings: ["〜を得る", "〜になる", "〜を理解する", "到着する"] },
  { id: 2, word: "run", meanings: ["走る", "経営する", "作動する"] },
  { id: 3, word: "book", meanings: ["本", "〜を予約する"] },
  { id: 4, word: "break", meanings: ["〜を壊す", "休憩", "（法律などを）破る"] },
  { id: 5, word: "make", meanings: ["〜を作る", "〜を…にする", "〜させる"] },
  { id: 6, word: "take", meanings: ["〜を取る", "（時間が）かかる", "（乗り物に）乗る"] },
  { id: 7, word: "leave", meanings: ["〜を去る", "〜を放置する", "休暇"] },
  { id: 8, word: "work", meanings: ["働く", "作動する", "作品"] },
  { id: 9, word: "mean", meanings: ["〜を意味する", "〜を意図する", "意地悪な"] },
  { id: 10, word: "bear", meanings: ["クマ", "〜に耐える", "（子を）産む"] },
  { id: 11, word: "bank", meanings: ["銀行", "川岸"] },
  { id: 12, word: "charge", meanings: ["料金", "〜を請求する", "〜を充電する", "責任", "〜を非難する"] },
  { id: 13, word: "fine", meanings: ["素晴らしい", "細かい", "罰金"] },
  { id: 14, word: "kind", meanings: ["親切な", "種類"] },
  { id: 15, word: "plant", meanings: ["植物", "工場", "〜を植える"] },
  { id: 16, word: "provide", meanings: ["〜を供給する", "〜を提供する"] },
  { id: 17, word: "offer", meanings: ["〜を申し出る", "〜を提供する", "申し出"] },
  { id: 18, word: "allow", meanings: ["〜を許可する", "〜を可能にする"] },
  { id: 19, word: "require", meanings: ["〜を必要とする", "〜を要求する"] },
  { id: 20, word: "suggest", meanings: ["〜を提案する", "〜をほのめかす"] },
  { id: 21, word: "consider", meanings: ["〜を考慮する", "〜とみなす"] },
  { id: 22, word: "increase", meanings: ["〜を増やす", "増える", "増加"] },
  { id: 23, word: "reduce", meanings: ["〜を減らす", "〜を縮小する"] },
  { id: 24, word: "indicate", meanings: ["〜を指し示す", "〜を示す"] },
  { id: 25, word: "regard", meanings: ["〜とみなす", "敬意"] },
  { id: 26, word: "affect", meanings: ["〜に影響を与える", "〜のフリをする"] },
  { id: 27, word: "determine", meanings: ["〜を決定する", "〜を特定する"] },
  { id: 28, word: "maintain", meanings: ["〜を維持する", "〜と主張する"] },
  { id: 29, word: "apply", meanings: ["申し込む", "〜を適用する", "（薬などを）塗る"] },
  { id: 30, word: "identify", meanings: ["〜を特定する", "〜を確認する"] },
  { id: 31, word: "establish", meanings: ["〜を設立する", "〜を確立する"] },
  { id: 32, word: "observe", meanings: ["〜を観察する", "（法律などを）遵守する", "〜と述べた"] },
  { id: 33, word: "assume", meanings: ["〜と仮定する", "（責任などを）引き受ける"] },
  { id: 34, word: "perceive", meanings: ["〜を感知する", "〜を理解する"] },
  { id: 35, word: "encourage", meanings: ["〜を励ます", "〜を促進する"] },
  { id: 36, word: "prevent", meanings: ["〜を妨げる", "〜を予防する"] },
  { id: 37, word: "reveal", meanings: ["〜を明らかにする", "〜を暴露する"] },
  { id: 38, word: "emerge", meanings: ["現れる", "（事実が）明らかになる"] },
  { id: 39, word: "remain", meanings: ["〜のままでいる", "残る"] },
  { id: 40, word: "contain", meanings: ["〜を含む", "（感情などを）抑える"] }
];

// ダミー選択肢（選択肢用プール）
const dummyMeanings = [
  "作る", "話す", "与える", "見る", "行く", "来る", "思う", "知る", "持つ", "使う",
  "買う", "売る", "書く", "読む", "食べる", "飲む", "開ける", "閉める", "呼ぶ", "待つ",
  "歩く", "飛ぶ", "泳ぐ", "助ける", "愛する", "探す", "教える", "学ぶ", "始める", "終わる",
  "破壊する", "建設する", "開発する", "説明する", "調査する", "比較する", "選択する", "改善する",
  "拒否する", "承認する", "受け入れる", "無視する", "推測する", "計算する", "表現する", "説明する"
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
  loadQuestion();
}

function playAudio() {
  if (!currentWord) return;
  const uttr = new SpeechSynthesisUtterance(currentWord.word);
  uttr.lang = 'en-US';
  speechSynthesis.speak(uttr);
}

function loadQuestion() {
  selectedMeanings.clear();
  document.getElementById('result-message').style.display = 'none';
  
  let source = currentMode === 'all' ? masterWords : masterWords.filter(w => reviewList.includes(w.id));
  
  if (source.length === 0) {
    document.getElementById('quiz-container').innerHTML = "<p style='text-align:center; padding:20px;'>復習する単語がありません！</p>";
    return;
  }

  currentWord = source[Math.floor(Math.random() * source.length)];
  document.getElementById('target-word').innerText = currentWord.word;
  playAudio();

  // 正解の意味 ＋ ダミー意味をシャッフル
  let pool = [...currentWord.meanings];
  let shuffledDummies = [...dummyMeanings].filter(m => !pool.includes(m)).sort(() => 0.5 - Math.random());
  
  while (pool.length < 20 && shuffledDummies.length > 0) {
    pool.push(shuffledDummies.pop());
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
    reviewList = reviewList.filter(id => id !== currentWord.id);
  } else {
    resultDiv.className = 'result wrong';
    resultDiv.innerText = `不正解... 正解は: ${currentWord.meanings.join(', ')}`;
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
