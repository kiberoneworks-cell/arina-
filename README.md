<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
  <title>🐷 Свинтус — карточная дуэль</title>
  <style>
    * {
      box-sizing: border-box;
      user-select: none;
    }

    body {
      background: linear-gradient(145deg, #1a472a 0%, #0e2a1a 100%);
      font-family: 'Segoe UI', 'Poppins', 'Quicksand', system-ui, sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 20px;
      margin: 0;
    }

    /* главный контейнер */
    .game-wrapper {
      max-width: 1200px;
      width: 100%;
      background: rgba(0, 0, 0, 0.35);
      backdrop-filter: blur(4px);
      border-radius: 4rem;
      padding: 1.5rem;
      box-shadow: 0 20px 35px rgba(0,0,0,0.5), inset 0 1px 0 rgba(255,255,200,0.2);
      border: 1px solid #ffd966aa;
    }

    /* верхняя зона: противник + стол */
    .battle-area {
      background: #2d2b1faa;
      border-radius: 2.5rem;
      padding: 1rem 1.5rem;
      margin-bottom: 1.5rem;
      backdrop-filter: blur(8px);
    }

    .opponent-area {
      display: flex;
      justify-content: space-between;
      align-items: center;
      flex-wrap: wrap;
      gap: 1rem;
      margin-bottom: 1rem;
    }

    .pig-badge {
      background: #00000066;
      border-radius: 2rem;
      padding: 0.3rem 1rem;
      font-weight: bold;
      color: #ffd966;
      font-size: 0.9rem;
    }

    .opponent-hand {
      background: #2c2418;
      border-radius: 2rem;
      padding: 0.5rem 1.2rem;
      color: #ffe1aa;
      font-weight: bold;
      font-size: 1.3rem;
      font-family: monospace;
      box-shadow: inset 0 0 5px #886633, 0 5px 10px black;
    }

    .table-card {
      background: #fef3da;
      border-radius: 1.8rem;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 0.7rem;
      gap: 1rem;
      flex-wrap: wrap;
    }

    .current-card {
      background: white;
      border-radius: 1.5rem;
      padding: 0.5rem 1.2rem;
      font-size: 2rem;
      font-weight: bold;
      text-align: center;
      min-width: 110px;
      box-shadow: 0 8px 0 #aa8c54;
      transform: translateY(-2px);
      font-family: monospace;
    }

    .deck-info {
      display: flex;
      gap: 1rem;
      background: #30271c;
      border-radius: 2rem;
      padding: 0.5rem 1.2rem;
    }

    .status {
      background: #f7b05ecc;
      border-radius: 2rem;
      padding: 0.5rem 1rem;
      font-weight: bold;
      text-align: center;
      color: #1e2a0c;
    }

    /* рука игрока */
    .player-hand {
      background: #1f3a27aa;
      border-radius: 2rem;
      padding: 1rem;
      margin: 1rem 0;
    }

    .hand-title {
      color: #ffeaac;
      margin-bottom: 0.7rem;
      font-size: 0.9rem;
      letter-spacing: 2px;
    }

    .cards-list {
      display: flex;
      flex-wrap: wrap;
      gap: 0.8rem;
      justify-content: center;
      align-items: center;
    }

    .card {
      background: #fffef7;
      width: 85px;
      height: 110px;
      border-radius: 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      font-size: 1.8rem;
      box-shadow: 0 7px 0 #ab8e54;
      transition: 0.07s linear;
      cursor: pointer;
      font-family: monospace;
      border: 1px solid #deb887;
      position: relative;
    }

    .card:active {
      transform: translateY(4px);
      box-shadow: 0 3px 0 #ab8e54;
    }

    .card.disabled, .disabled-card {
      opacity: 0.5;
      pointer-events: none;
      filter: grayscale(0.2);
    }

    .card-suit {
      font-size: 2.3rem;
    }

    .card-rank {
      font-size: 1.4rem;
      font-weight: 800;
    }

    .special-badge {
      font-size: 0.65rem;
      background: #ffb347;
      border-radius: 20px;
      padding: 2px 6px;
      color: #2c1a00;
      margin-top: 4px;
    }

    /* кнопки действий */
    .action-bar {
      display: flex;
      gap: 1rem;
      justify-content: center;
      margin-top: 1rem;
    }

    button {
      background: #ffcf7a;
      border: none;
      padding: 0.7rem 1.5rem;
      border-radius: 2rem;
      font-weight: bold;
      font-size: 1rem;
      cursor: pointer;
      transition: 0.08s linear;
      box-shadow: 0 4px 0 #8b6946;
      font-family: inherit;
    }

    button:active {
      transform: translateY(2px);
      box-shadow: 0 2px 0 #8b6946;
    }

    button:disabled {
      opacity: 0.5;
      transform: none;
      cursor: not-allowed;
    }

    .reset-btn {
      background: #bd7b4a;
      color: white;
      box-shadow: 0 4px 0 #5e3a22;
    }

    .log-area {
      background: #00000088;
      border-radius: 1.5rem;
      padding: 0.6rem 1rem;
      margin-top: 1rem;
      font-size: 0.8rem;
      color: #ffeca2;
      max-height: 70px;
      overflow-y: auto;
    }

    @media (max-width: 650px) {
      .card { width: 70px; height: 92px; font-size: 1.4rem; }
      .card-suit { font-size: 1.8rem; }
      .current-card { font-size: 1.5rem; min-width: 80px; }
    }
  </style>
</head>
<body>
<div class="game-wrapper">
  <div class="battle-area">
    <div class="opponent-area">
      <div class="pig-badge">🐗 СВИНТУС-КОМПЬЮТЕР</div>
      <div class="opponent-hand" id="computerCardsCount">🐷 карт: 6</div>
    </div>
    <div class="table-card">
      <div class="deck-info">
        <span>📚 Колода: <span id="deckSize">30</span></span>
        <span>🗑️ Сброс: <span id="discardSize">0</span></span>
      </div>
      <div class="current-card" id="currentTopCard">🎴 ---</div>
      <div class="status" id="turnStatus">🐷 Ход: ИГРОК</div>
    </div>
  </div>

  <div class="player-hand">
    <div class="hand-title">🐖 ТВОИ КАРТЫ (нажми, чтобы сходить)</div>
    <div class="cards-list" id="playerCardsContainer"></div>
  </div>

  <div class="action-bar">
    <button id="drawBtn" disabled>📥 Взять карту (если нет хода)</button>
    <button id="resetGameBtn" class="reset-btn">🔄 Новая игра</button>
  </div>
  <div class="log-area" id="gameLog">
    🐽 Добро пожаловать в Свинтус! <br>
    Цель: избавиться от карт. Спецэффекты: Валет(🐗 +2 карты сопернику), Дама(⏭️ пропуск), Король(🔄 доп. ход).
  </div>
</div>

<script>
  // ---------- Конфигурация игры ----------
  const SUITS = ['♥', '♦', '♣', '♠'];
  const SUIT_NAMES = { '♥': 'черви', '♦': 'бубны', '♣': 'крести', '♠': 'пики' };
  const RANKS = ['6', '7', '8', '9', '10', 'J', 'Q', 'K', 'A'];
  
  // эффекты для спецкарт
  function getCardEffect(rank) {
    if (rank === 'J') return 'draw2_skip';     // Свинтус — соперник берёт 2 и пропускает ход
    if (rank === 'Q') return 'skip';           // Копилка — следующий игрок пропускает ход
    if (rank === 'K') return 'extra_turn';     // Хряк — дополнительный ход текущему игроку
    return null;
  }

  class PigGame {
    constructor() {
      this.deck = [];            // массив объектов {suit, rank, effect}
      this.discardPile = [];     // сброшенные карты (верхняя — текущая на столе)
      this.playerHand = [];
      this.computerHand = [];
      this.currentPlayer = 'player'; // 'player' или 'computer'
      this.waitingForAI = false;
      this.gameOver = false;
      this.extraTurnFlag = false;   // дополнительный ход для текущего
      this.skipNextFlag = false;    // пропуск следующего игрока
      
      // DOM элементы
      this.playerContainer = document.getElementById('playerCardsContainer');
      this.computerCountSpan = document.getElementById('computerCardsCount');
      this.deckSizeSpan = document.getElementById('deckSize');
      this.discardSizeSpan = document.getElementById('discardSize');
      this.currentCardSpan = document.getElementById('currentTopCard');
      this.turnStatusSpan = document.getElementById('turnStatus');
      this.drawBtn = document.getElementById('drawBtn');
      this.resetBtn = document.getElementById('resetGameBtn');
      this.logDiv = document.getElementById('gameLog');
      
      this.initEventListeners();
      this.newGame();
    }
    
    // логирование
    addLog(msg) {
      const p = document.createElement('div');
      p.innerHTML = msg;
      this.logDiv.appendChild(p);
      this.logDiv.scrollTop = this.logDiv.scrollHeight;
      while(this.logDiv.children.length > 8) this.logDiv.removeChild(this.logDiv.firstChild);
    }
    
    // создание колоды 36 карт
    createDeck() {
      let deck = [];
      for (let suit of SUITS) {
        for (let rank of RANKS) {
          deck.push({
            suit: suit,
            rank: rank,
            effect: getCardEffect(rank),
            display: `${rank}${suit}`
          });
        }
      }
      return this.shuffle(deck);
    }
    
    shuffle(deck) {
      for (let i = deck.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [deck[i], deck[j]] = [deck[j], deck[i]];
      }
      return deck;
    }
    
    // старт новой игры
    newGame() {
      let fullDeck = this.createDeck();
      this.deck = [...fullDeck];
      this.discardPile = [];
      this.playerHand = [];
      this.computerHand = [];
      this.currentPlayer = 'player';
      this.gameOver = false;
      this.extraTurnFlag = false;
      this.skipNextFlag = false;
      this.waitingForAI = false;
      
      // раздача по 6 карт
      for (let i = 0; i < 6; i++) {
        this.playerHand.push(this.deck.pop());
        this.computerHand.push(this.deck.pop());
      }
      
      // открыть первую карту на стол (сброс)
      let topCard = this.deck.pop();
      this.discardPile.push(topCard);
      // если первая карта спец — её эффект не срабатывает (только начало)
      
      this.updateUI();
      this.addLog(`🎴 Игра начата! Верхняя карта: ${topCard.display}. Ход игрока.`);
      
      // проверим, может у игрока нет ходов? -> автовзятие
      setTimeout(() => { this.checkPlayerAutoDrawIfNeeded(); }, 100);
    }
    
    // обновление интерфейса (руки, счёт, кнопки)
    updateUI() {
      // отрисовка руки игрока
      this.playerContainer.innerHTML = '';
      for (let i = 0; i < this.playerHand.length; i++) {
        const card = this.playerHand[i];
        const cardDiv = document.createElement('div');
        cardDiv.className = 'card';
        if (this.gameOver || this.currentPlayer !== 'player' || this.waitingForAI) cardDiv.classList.add('disabled');
        const suitColor = (card.suit === '♥' || card.suit === '♦') ? '#c33' : '#222';
        cardDiv.style.color = suitColor;
        let effectText = '';
        if (card.effect === 'draw2_skip') effectText = '🐗 свинтус';
        else if (card.effect === 'skip') effectText = '⏭️ копилка';
        else if (card.effect === 'extra_turn') effectText = '🔄 хряк';
        cardDiv.innerHTML = `
          <div class="card-rank">${card.rank}</div>
          <div class="card-suit">${card.suit}</div>
          ${effectText ? `<div class="special-badge">${effectText}</div>` : ''}
        `;
        cardDiv.addEventListener('click', (e) => {
          e.stopPropagation();
          if (this.gameOver || this.currentPlayer !== 'player' || this.waitingForAI) return;
          this.playCardFromPlayer(i);
        });
        this.playerContainer.appendChild(cardDiv);
      }
      
      // компьютер: кол-во карт
      this.computerCountSpan.innerHTML = `🐗 карт: ${this.computerHand.length}`;
      // колода / сброс
      this.deckSizeSpan.innerText = this.deck.length;
      this.discardSizeSpan.innerText = this.discardPile.length;
      const currentCard = this.discardPile[this.discardPile.length-1];
      this.currentCardSpan.innerHTML = `${currentCard.display}`;
      this.currentCardSpan.style.color = (currentCard.suit === '♥' || currentCard.suit === '♦') ? '#e06666' : '#2c3e2f';
      
      // статус и кнопка взятия (доступна только если ход игрока, нет возможности сыграть)
      if (!this.gameOver && this.currentPlayer === 'player' && !this.waitingForAI) {
        this.turnStatusSpan.innerHTML = '🐷 Ход: ТВОЙ 👈';
        // кнопка взять доступна только если у игрока нет ни одной карты подходящей под текущую
        const hasPlayable = this.hasPlayableCard(this.playerHand);
        if (!hasPlayable) this.drawBtn.disabled = false;
        else this.drawBtn.disabled = true;
      } else if (!this.gameOver && this.currentPlayer === 'computer') {
        this.turnStatusSpan.innerHTML = '🤖 Ход: КОМПЬЮТЕР ...';
        this.drawBtn.disabled = true;
      } else {
        this.drawBtn.disabled = true;
      }
      if (this.gameOver) {
        this.turnStatusSpan.innerHTML = this.playerHand.length === 0 ? '🏆 ПОБЕДА! Ты свинский король!' : '💀 ПОРАЖЕНИЕ... Свинтус сильнее';
        this.drawBtn.disabled = true;
      }
    }
    
    // есть ли у игрока карта, которую можно сыграть?
    hasPlayableCard(hand) {
      if (hand.length === 0) return false;
      const top = this.discardPile[this.discardPile.length-1];
      for (let card of hand) {
        if (card.suit === top.suit || card.rank === top.rank) return true;
        // спецкарты всегда можно сыграть (по правилам свинтуса любую спецкарту можно положить в любой момент)
        if (card.effect !== null) return true; // упрощение: любую спец карту можно кинуть на стол
      }
      return false;
    }
    
    // можно ли сыграть конкретную карту
    isCardPlayable(card) {
      const top = this.discardPile[this.discardPile.length-1];
      if (card.suit === top.suit || card.rank === top.rank) return true;
      if (card.effect !== null) return true; // спецкарты всегда играются
      return false;
    }
    
    // сыграть карту от имени игрока
    playCardFromPlayer(index) {
      if (this.gameOver || this.currentPlayer !== 'player' || this.waitingForAI) return;
      const card = this.playerHand[index];
      if (!this.isCardPlayable(card)) {
        this.addLog(`❌ Карта ${card.display} не подходит! (масть/достоинство или используй спец)`);
        return;
      }
      
      // играем карту
      this.playerHand.splice(index, 1);
      this.applyCardEffectAndNextTurn(card, 'player');
      this.updateUI();
      
      // проверка победы
      if (this.playerHand.length === 0) {
        this.gameOver = true;
        this.addLog(`🎉🎉 ВЫ ПОБЕДИЛИ! Все карты скинуты! Поздравляю! 🎉🎉`);
        this.updateUI();
        return;
      }
      
      // после хода, если игра не окончена и ход переключен на компьютер -> AI ходит
      if (!this.gameOver && this.currentPlayer === 'computer') {
        this.startComputerTurn();
      } else if (!this.gameOver && this.currentPlayer === 'player') {
        // если у игрока снова ход (например extra turn) — проверяем автовзятие
        this.updateUI();
        this.checkPlayerAutoDrawIfNeeded();
      } else {
        this.updateUI();
      }
    }
    
    // Применяет эффект карты и определяет следующего игрока
    applyCardEffectAndNextTurn(card, playedBy) {
      // кладем карту в сброс
      this.discardPile.push(card);
      this.addLog(`🎴 ${playedBy === 'player' ? 'Игрок' : 'Компьютер'} сыграл ${card.display} ${card.effect ? `[${this.getEffectName(card.effect)}]` : ''}`);
      
      // сбрасываем флаги перед эффектами (кроме тех, что будут переопределены)
      let extra = false;
      let skip = false;
      let drawForOpponent = 0;
      
      if (card.effect === 'draw2_skip') {
        drawForOpponent = 2;
        skip = true;
        this.addLog(`🐗 Эффект СВИНТУС: соперник берёт 2 карты и пропускает ход!`);
      } else if (card.effect === 'skip') {
        skip = true;
        this.addLog(`🐷 Эффект КОПИЛКА: следующий игрок пропускает ход!`);
      } else if (card.effect === 'extra_turn') {
        extra = true;
        this.addLog(`🐽 Эффект ХРЯК: игрок получает дополнительный ход!`);
      }
      
      // применение взятия карт для оппонента
      let opponent = (playedBy === 'player') ? 'computer' : 'player';
      if (drawForOpponent > 0) {
        for (let i = 0; i < drawForOpponent; i++) {
          const drawn = this.drawOneCardFromDeck();
          if (drawn) {
            if (opponent === 'player') this.playerHand.push(drawn);
            else this.computerHand.push(drawn);
            this.addLog(`📦 ${opponent === 'player' ? 'Игрок' : 'Комп'} берёт карту: ${drawn.display}`);
          } else {
            this.addLog(`⚠️ Колода пуста, карт не хватило!`);
          }
        }
        this.updateUI();
      }
      
      // определяем, кто ходит следующим
      // базовая смена: следующий игрок (если не extra)
      let next = (playedBy === 'player') ? 'computer' : 'player';
      
      if (extra) {
        next = playedBy;     // доп ход тому же
      } else if (skip) {
        // пропуск следующего: меняем дважды
        if (!extra) {
          next = (next === 'player') ? 'computer' : 'player';
        }
      }
      
      // дополнительно если у нас был флаг skipNext из прошлого? нет, мы его реализовали выше.
      this.currentPlayer = next;
      
      // после всех эффектов проверяем, что если у текущего игрока рука пуста, победа
      if (this.playerHand.length === 0) this.gameOver = true;
      if (this.computerHand.length === 0) this.gameOver = true;
      
      if (!this.gameOver && this.currentPlayer === 'player') {
        this.addLog(`✨ Теперь ход ИГРОКА`);
      } else if (!this.gameOver && this.currentPlayer === 'computer') {
        this.addLog(`🤖 Ход перешёл к компьютеру`);
      }
    }
    
    getEffectName(effect) {
      if (effect === 'draw2_skip') return 'Свинтус (+2, пропуск)';
      if (effect === 'skip') return 'Копилка (пропуск)';
      if (effect === 'extra_turn') return 'Хряк (доп.ход)';
      return '';
    }
    
    // взять одну карту из колоды (с перетасовкой сброса)
    drawOneCardFromDeck() {
      if (this.deck.length === 0) {
        if (this.discardPile.length <= 1) {
          this.addLog(`❌ Нет карт для добора!`);
          return null;
        }
        // перемешиваем сброс, кроме текущей верхней
        let currentTop = this.discardPile.pop();
        this.deck = this.shuffle([...this.discardPile]);
        this.discardPile = [currentTop];
        this.addLog(`🃏 Колода пуста, перемешали сброс!`);
        this.updateUI();
      }
      return this.deck.pop();
    }
    
    // игрок берёт карту (если нет ходов) вызывается вручную через кнопку или автоматом
    playerDrawCard() {
      if (this.gameOver || this.currentPlayer !== 'player' || this.waitingForAI) return false;
      const drawn = this.drawOneCardFromDeck();
      if (!drawn) return false;
      this.playerHand.push(drawn);
      this.addLog(`📥 Вы взяли карту: ${drawn.display}`);
      this.updateUI();
      // после взятия не передаём ход, игрок может сыграть взятую карту (если она подходит)
      return true;
    }
    
    // автоматическая проверка: если у игрока нет хода, принудительно берём карту
    checkPlayerAutoDrawIfNeeded() {
      if (this.gameOver || this.currentPlayer !== 'player' || this.waitingForAI) return;
      if (!this.hasPlayableCard(this.playerHand)) {
        this.addLog(`⚠️ У вас нет подходящей карты! Берёте одну из колоды...`);
        this.playerDrawCard();
        // после взятия снова проверим, если всё ещё нет ходов? ход перейдёт?
        if (!this.hasPlayableCard(this.playerHand) && !this.gameOver) {
          this.addLog(`❌ И после взятия нет хода, передаём ход компьютеру.`);
          this.currentPlayer = 'computer';
          this.updateUI();
          this.startComputerTurn();
        } else {
          this.updateUI();
        }
      } else {
        this.updateUI();
      }
    }
    
    // ---------- Логика компьютера (AI) ----------
    async startComputerTurn() {
      if (this.gameOver || this.currentPlayer !== 'computer') return;
      this.waitingForAI = true;
      this.updateUI();
      await this.delay(500);
      if (this.gameOver || this.currentPlayer !== 'computer') {
        this.waitingForAI = false;
        return;
      }
      
      // ищем играбельную карту
      let playableIndex = -1;
      for (let i = 0; i < this.computerHand.length; i++) {
        if (this.isCardPlayable(this.computerHand[i])) {
          playableIndex = i;
          break;
        }
      }
      
      if (playableIndex !== -1) {
        // компьютер играет карту
        const card = this.computerHand[playableIndex];
        this.computerHand.splice(playableIndex, 1);
        this.applyCardEffectAndNextTurn(card, 'computer');
        this.updateUI();
        
        if (this.computerHand.length === 0) {
          this.gameOver = true;
          this.addLog(`💀 Компьютер выиграл! Вы свинтусованы...`);
          this.waitingForAI = false;
          this.updateUI();
          return;
        }
        
        // после хода компа, определяем следующий ход
        if (!this.gameOver && this.currentPlayer === 'player') {
          this.waitingForAI = false;
          this.updateUI();
          this.checkPlayerAutoDrawIfNeeded();
        } else if (!this.gameOver && this.currentPlayer === 'computer') {
          // компьютер ходит повторно (extraTurn)
          this.waitingForAI = false;
          this.startComputerTurn();
        } else {
          this.waitingForAI = false;
          this.updateUI();
        }
      } else {
        // нет подходящих карт -> берём одну
        this.addLog(`🤖 У компьютера нет хода, берёт карту.`);
        const drawn = this.drawOneCardFromDeck();
        if (drawn) {
          this.computerHand.push(drawn);
          this.addLog(`🤖 Компьютер взял ${drawn.display}`);
          this.updateUI();
          // проверяем, может теперь есть подходящая?
          let nowPlayable = false;
          for (let c of this.computerHand) if (this.isCardPlayable(c)) { nowPlayable = true; break; }
          if (nowPlayable) {
            this.addLog(`🤖 Компьютер может сыграть, повторный ход`);
            this.waitingForAI = false;
            this.startComputerTurn();
            return;
          }
        }
        // всё равно нет хода — ход переходит игроку
        this.currentPlayer = 'player';
        this.addLog(`🤖 Компьютер пропускает ход. Ваша очередь!`);
        this.waitingForAI = false;
        this.updateUI();
        this.checkPlayerAutoDrawIfNeeded();
      }
      this.waitingForAI = false;
      this.updateUI();
    }
    
    delay(ms) { return new Promise(resolve => setTimeout(resolve, ms)); }
    
    initEventListeners() {
      this.drawBtn.addEventListener('click', () => {
        if (this.gameOver || this.currentPlayer !== 'player' || this.waitingForAI) return;
        if (this.hasPlayableCard(this.playerHand)) {
          this.addLog(`У вас есть ход! Нельзя взять карту, сначала сыграйте.`);
          return;
        }
        this.playerDrawCard();
        this.updateUI();
        // после взятия если всё ещё нет хода, ход передаётся компьютеру
        if (!this.hasPlayableCard(this.playerHand) && !this.gameOver && this.currentPlayer === 'player') {
          this.addLog(`Нет хода после взятия, передача хода компьютеру.`);
          this.currentPlayer = 'computer';
          this.updateUI();
          this.startComputerTurn();
        } else {
          this.updateUI();
        }
      });
      
      this.resetBtn.addEventListener('click', () => {
        this.newGame();
      });
    }
  }
  
  // запуск игры после загрузки
  window.addEventListener('DOMContentLoaded', () => {
    window.game = new PigGame();
  });
</script>
</body>
</html>
