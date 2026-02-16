<!DOCTYPE html>  
  
<html lang="ru">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>Карточная игра "Пидор"</title>  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
        }  
  
```  
    body {  
        font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;  
        background: linear-gradient(135deg, #1e3c72 0%, #2a5298 100%);  
        min-height: 100vh;  
        display: flex;  
        justify-content: center;  
        align-items: center;  
        color: white;  
    }  
  
    .game-container {  
        width: 95%;  
        max-width: 1400px;  
        padding: 20px;  
    }  
  
    .header {  
        text-align: center;  
        margin-bottom: 30px;  
    }  
  
    .header h1 {  
        font-size: 2.5em;  
        text-shadow: 2px 2px 4px rgba(0,0,0,0.5);  
        margin-bottom: 10px;  
    }  
  
    .game-info {  
        display: flex;  
        justify-content: space-around;  
        background: rgba(255,255,255,0.1);  
        padding: 15px;  
        border-radius: 10px;  
        margin-bottom: 20px;  
        backdrop-filter: blur(10px);  
    }  
  
    .info-item {  
        text-align: center;  
    }  
  
    .info-item strong {  
        display: block;  
        font-size: 1.2em;  
        margin-bottom: 5px;  
    }  
  
    .game-board {  
        background: rgba(0,0,0,0.3);  
        border-radius: 20px;  
        padding: 30px;  
        min-height: 600px;  
        position: relative;  
        backdrop-filter: blur(10px);  
    }  
  
    .players-area {  
        display: grid;  
        grid-template-columns: repeat(3, 1fr);  
        gap: 20px;  
        margin-bottom: 30px;  
    }  
  
    .player {  
        background: rgba(255,255,255,0.1);  
        border-radius: 15px;  
        padding: 15px;  
        border: 3px solid transparent;  
        transition: all 0.3s;  
    }  
  
    .player.active {  
        border-color: #ffd700;  
        box-shadow: 0 0 20px rgba(255,215,0,0.5);  
    }  
  
    .player.out {  
        opacity: 0.5;  
        filter: grayscale(1);  
    }  
  
    .player-header {  
        display: flex;  
        justify-content: space-between;  
        align-items: center;  
        margin-bottom: 10px;  
    }  
  
    .player-name {  
        font-weight: bold;  
        font-size: 1.2em;  
    }  
  
    .cards-count {  
        background: rgba(255,255,255,0.2);  
        padding: 5px 10px;  
        border-radius: 5px;  
        font-size: 0.9em;  
    }  
  
    .player-cards {  
        min-height: 120px;  
        display: flex;  
        flex-wrap: wrap;  
        gap: 5px;  
        justify-content: center;  
        border-radius: 10px;  
        transition: all 0.3s;  
    }  
  
    .player-cards.transferable {  
        cursor: pointer;  
        border: 2px dashed #ffd700;  
        padding: 10px;  
        background: rgba(255, 215, 0, 0.1);  
    }  
  
    .player-cards.transferable:hover {  
        background: rgba(255, 215, 0, 0.2);  
        transform: scale(1.02);  
    }  
  
    .card {  
        width: 60px;  
        height: 85px;  
        background: white;  
        border-radius: 8px;  
        display: flex;  
        flex-direction: column;  
        justify-content: space-between;  
        padding: 5px;  
        cursor: pointer;  
        transition: all 0.3s;  
        position: relative;  
        box-shadow: 0 2px 5px rgba(0,0,0,0.3);  
    }  
  
    .card:hover:not(.back) {  
        transform: translateY(-10px) scale(1.05);  
        box-shadow: 0 5px 15px rgba(0,0,0,0.5);  
    }  
  
    .card.selected {  
        transform: translateY(-15px) scale(1.1);  
        box-shadow: 0 0 20px rgba(255, 215, 0, 0.8);  
        border: 3px solid #ffd700;  
    }  
  
    .card.back {  
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);  
        cursor: default;  
    }  
  
    .card.back:hover {  
        transform: none;  
    }  
  
    .card-suit {  
        font-size: 1.5em;  
        text-align: center;  
    }  
  
    .card-rank {  
        font-size: 1.2em;  
        font-weight: bold;  
        text-align: center;  
    }  
  
    .red {  
        color: #d32f2f;  
    }  
  
    .black {  
        color: #000;  
    }  
  
    .center-area {  
        text-align: center;  
        margin: 30px 0;  
    }  
  
    .deck-area {  
        display: flex;  
        justify-content: center;  
        align-items: center;  
        gap: 30px;  
        margin: 20px 0;  
    }  
  
    .deck-stack {  
        position: relative;  
        width: 80px;  
        height: 110px;  
        cursor: pointer;  
        transition: transform 0.3s;  
    }  
  
    .deck-stack:hover {  
        transform: scale(1.1);  
    }  
  
    .deck-stack.disabled {  
        cursor: not-allowed;  
        opacity: 0.5;  
    }  
  
    .deck-stack.disabled:hover {  
        transform: none;  
    }  
  
    .deck-stack .card {  
        position: absolute;  
        top: 0;  
        left: 0;  
    }  
  
    .deck-stack .card:nth-child(1) { transform: translate(0px, 0px); }  
    .deck-stack .card:nth-child(2) { transform: translate(2px, 2px); }  
    .deck-stack .card:nth-child(3) { transform: translate(4px, 4px); }  
  
    .deck-count {  
        text-align: center;  
        margin-top: 5px;  
        font-weight: bold;  
        font-size: 1.1em;  
    }  
  
    .table-cards {  
        min-height: 150px;  
        display: flex;  
        justify-content: center;  
        align-items: center;  
        gap: 10px;  
        margin: 20px 0;  
        padding: 20px;  
        background: rgba(255,255,255,0.05);  
        border-radius: 15px;  
    }  
  
    .govno-cards {  
        display: flex;  
        gap: 5px;  
        justify-content: center;  
        margin-top: 10px;  
    }  
  
    .controls {  
        display: flex;  
        justify-content: center;  
        gap: 15px;  
        margin-top: 20px;  
    }  
  
    button {  
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);  
        color: white;  
        border: none;  
        padding: 12px 30px;  
        font-size: 1.1em;  
        border-radius: 8px;  
        cursor: pointer;  
        transition: all 0.3s;  
        font-weight: bold;  
    }  
  
    button:hover:not(:disabled) {  
        transform: scale(1.05);  
        box-shadow: 0 5px 15px rgba(0,0,0,0.3);  
    }  
  
    button:disabled {  
        opacity: 0.5;  
        cursor: not-allowed;  
    }  
  
    .message {  
        background: rgba(255,215,0,0.2);  
        border: 2px solid #ffd700;  
        padding: 15px;  
        border-radius: 10px;  
        margin: 20px 0;  
        text-align: center;  
        font-size: 1.2em;  
        font-weight: bold;  
    }  
  
    .setup-screen {  
        background: rgba(0,0,0,0.5);  
        padding: 40px;  
        border-radius: 20px;  
        text-align: center;  
        max-width: 500px;  
        margin: 0 auto;  
        backdrop-filter: blur(10px);  
    }  
  
    .setup-screen h2 {  
        margin-bottom: 30px;  
        font-size: 2em;  
    }  
  
    .setup-screen label {  
        display: block;  
        margin: 20px 0 10px;  
        font-size: 1.2em;  
    }  
  
    .setup-screen select,  
    .setup-screen input {  
        width: 100%;  
        padding: 12px;  
        font-size: 1.1em;  
        border-radius: 8px;  
        border: none;  
        margin-bottom: 15px;  
    }  
  
    .trump-indicator {  
        display: inline-block;  
        padding: 10px 20px;  
        background: rgba(255,215,0,0.3);  
        border: 2px solid #ffd700;  
        border-radius: 10px;  
        font-size: 1.3em;  
        margin: 10px;  
    }  
  
    .log {  
        background: rgba(0,0,0,0.3);  
        padding: 15px;  
        border-radius: 10px;  
        max-height: 150px;  
        overflow-y: auto;  
        margin-top: 20px;  
        font-size: 0.9em;  
    }  
  
    .log-entry {  
        padding: 5px 0;  
        border-bottom: 1px solid rgba(255,255,255,0.1);  
    }  
  
    @keyframes cardFlip {  
        0% { transform: rotateY(0deg); }  
        50% { transform: rotateY(90deg); }  
        100% { transform: rotateY(0deg); }  
    }  
  
    .card.flipping {  
        animation: cardFlip 0.6s;  
    }  
  
    .modal {  
        display: none;  
        position: fixed;  
        top: 0;  
        left: 0;  
        width: 100%;  
        height: 100%;  
        background: rgba(0,0,0,0.8);  
        justify-content: center;  
        align-items: center;  
        z-index: 1000;  
    }  
  
    .modal.active {  
        display: flex;  
    }  
  
    .modal-content {  
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);  
        padding: 40px;  
        border-radius: 20px;  
        text-align: center;  
        max-width: 500px;  
    }  
  
    .modal-content h2 {  
        font-size: 2.5em;  
        margin-bottom: 20px;  
    }  
</style>  
```  
  
</head>  
<body>  
    <div class="game-container">  
        <div class="header">  
            <h1>🃏 Карточная игра "Пидор" 🃏</h1>  
        </div>  
  
```  
    <div id="setupScreen" class="setup-screen">  
        <h2>Настройка игры</h2>  
        <label for="playerCount">Количество игроков:</label>  
        <select id="playerCount">  
            <option value="3">3 игрока</option>  
            <option value="4" selected>4 игрока</option>  
            <option value="5">5 игроков</option>  
            <option value="6">6 игроков</option>  
        </select>  
          
        <label for="deckType">Тип колоды:</label>  
        <select id="deckType">  
            <option value="36" selected>36 карт (от 6 до туза)</option>  
            <option value="52">52 карты (от 2 до туза)</option>  
        </select>  
  
        <div style="margin-top: 30px;">  
            <button onclick="startGame()" style="font-size: 1.3em; padding: 15px 40px;">  
                Начать игру  
            </button>  
        </div>  
    </div>  
  
    <div id="gameBoard" class="game-board" style="display: none;">  
        <div class="game-info">  
            <div class="info-item">  
                <strong>Фаза:</strong>  
                <span id="gamePhase">Раскидка</span>  
            </div>  
            <div class="info-item">  
                <strong>Козырь:</strong>  
                <span id="trumpDisplay">-</span>  
            </div>  
            <div class="info-item">  
                <strong>Текущий ход:</strong>  
                <span id="currentPlayer">-</span>  
            </div>  
        </div>  
  
        <div id="message" class="message" style="display: none;"></div>  
  
        <div class="players-area" id="playersArea"></div>  
  
        <div class="center-area">  
            <h3>Колода и стол</h3>  
            <div class="deck-area">  
                <div>  
                    <div class="deck-stack" id="deckStack" onclick="drawCardFromDeck()"></div>  
                    <div class="deck-count" id="deckCount">0 карт</div>  
                </div>  
                <div>  
                    <h4>Стол</h4>  
                    <div class="table-cards" id="tableCards"></div>  
                </div>  
            </div>  
              
            <div class="controls">  
                <button id="drawDeckBtn" onclick="drawCardFromDeck()" style="display: none;">  
                    Взять карту из колоды  
                </button>  
                <button id="takeBottomBtn" onclick="takeBottomCard()" style="display: none;">  
                    Взять нижнюю карту (не могу отбиться)  
                </button>  
                <button id="takeGovnoBtn" onclick="takeGovno()" style="display: none;">  
                    Беру говно!  
                </button>  
                <button id="declareOneCardBtn" onclick="declareOneCard()" style="display: none;">  
                    Объявить "Одна карта!"  
                </button>  
            </div>  
        </div>  
  
        <div class="log" id="gameLog"></div>  
    </div>  
  
    <div id="winModal" class="modal">  
        <div class="modal-content">  
            <h2>🎉 Игра окончена! 🎉</h2>  
            <p id="winMessage" style="font-size: 1.5em; margin: 20px 0;"></p>  
            <button onclick="location.reload()" style="font-size: 1.2em;">  
                Новая игра  
            </button>  
        </div>  
    </div>  
</div>  
  
<script>  
    // Игровое состояние  
    let game = {  
        players: [],  
        deck: [],  
        trump: null,  
        trumpSuit: null,  
        tableCards: [],  
        currentPlayer: 0,  
        phase: 'setup', // setup, dealing, raskidka, main, final  
        dealer: 0,  
        deckType: 36,  
        playerCount: 4,  
        selectedCard: null,  
        selectedCardIndex: -1,  
        waitingForOtboi: false,  
        playerMustAct: false,  
        skipPlayers: new Set(), // игроки которые пропускают ходы (у них 0 карт или взяли карту)  
        lastAttacker: -1 // последний атакующий для определения следующей атаки  
    };  
  
    const suits = ['♠', '♥', '♦', '♣'];  
    const suitNames = { '♠': 'Пики', '♥': 'Черви', '♦': 'Бубны', '♣': 'Трефы' };  
    const ranks36 = ['6', '7', '8', '9', '10', 'В', 'Д', 'К', 'Т'];  
    const ranks52 = ['2', '3', '4', '5', '6', '7', '8', '9', '10', 'В', 'Д', 'К', 'Т'];  
  
    function createDeck(deckType) {  
        const ranks = deckType === 36 ? ranks36 : ranks52;  
        const deck = [];  
        for (let suit of suits) {  
            for (let rank of ranks) {  
                deck.push({ rank, suit, value: ranks.indexOf(rank) });  
            }  
        }  
        return shuffle(deck);  
    }  
  
    function shuffle(array) {  
        for (let i = array.length - 1; i > 0; i--) {  
            const j = Math.floor(Math.random() * (i + 1));  
            [array[i], array[j]] = [array[j], array[i]];  
        }  
        return array;  
    }  
  
    function startGame() {  
        const playerCount = parseInt(document.getElementById('playerCount').value);  
        const deckType = parseInt(document.getElementById('deckType').value);  
          
        game.playerCount = playerCount;  
        game.deckType = deckType;  
        game.deck = createDeck(deckType);  
        game.dealer = Math.floor(Math.random() * playerCount);  
          
        // Создание игроков  
        game.players = [];  
        for (let i = 0; i < playerCount; i++) {  
            game.players.push({  
                id: i,  
                name: i === 0 ? 'Вы' : `Игрок ${i}`,  
                hand: [],  
                govno: [],  
                openCards: [],  
                isOut: false,  
                declaredOneCard: false  
            });  
        }  
  
        document.getElementById('setupScreen').style.display = 'none';  
        document.getElementById('gameBoard').style.display = 'block';  
          
        dealGovno();  
    }  
  
    function dealGovno() {  
        log('Раздача говна...');  
        game.phase = 'dealing';  
          
        // Раздать по 2 закрытые карты (говно) и 1 открытую  
        for (let player of game.players) {  
            player.govno = [game.deck.pop(), game.deck.pop()];  
            player.openCards = [game.deck.pop()];  
        }  
          
        updateDisplay();  
        setTimeout(() => startRaskidka(), 1000);  
    }  
  
    function startRaskidka() {  
        log('Начало раскидки!');  
        game.phase = 'raskidka';  
        game.currentPlayer = (game.dealer + 1) % game.playerCount;  
        updateDisplay();  
          
        if (game.currentPlayer === 0) {  
            showMessage('Ваш ход! Берите карту из колоды и передавайте или кладите себе.');  
        } else {  
            setTimeout(() => aiRaskidka(), 1000);  
        }  
    }  
  
    function aiRaskidka() {  
        if (game.deck.length === 0) {  
            finishRaskidka();  
            return;  
        }  
  
        const player = game.players[game.currentPlayer];  
        const card = game.deck.pop();  
          
        log(`${player.name} берёт карту из колоды`);  
          
        // Попытка передать карту (по часовой стрелке, первому подходящему)  
        let transferred = false;  
        for (let i = 1; i <= game.playerCount; i++) {  
            const targetIdx = (game.currentPlayer + i) % game.playerCount;  
            const target = game.players[targetIdx];  
              
            if (target.openCards.length > 0) {  
                const topCard = target.openCards[target.openCards.length - 1];  
                if (canTransfer(card, topCard)) {  
                    target.openCards.push(card);  
                    log(`${player.name} передаёт ${cardToString(card)} игроку ${target.name}`);  
                    transferred = true;  
                    break;  
                }  
            }  
        }  
          
        if (!transferred) {  
            player.openCards.push(card);  
            log(`${player.name} кладёт ${cardToString(card)} себе`);  
              
            // Проверка продолжения хода  
            if (player.openCards.length >= 2) {  
                const last = player.openCards[player.openCards.length - 1];  
                const prevLast = player.openCards[player.openCards.length - 2];  
                  
                const ranks = game.deckType === 36 ? ranks36 : ranks52;  
                const maxRank = ranks.length - 1;  
                  
                if (last.value !== prevLast.value + 1 &&   
                    !(prevLast.value === maxRank && last.value === 0)) {  
                    game.currentPlayer = (game.currentPlayer + 1) % game.playerCount;  
                }  
            }  
        }  
          
        // После каждого хода AI также проверяем можно ли передать свою верхнюю карту  
        // НО только если это не последняя карта  
        if (player.openCards.length > 1) {  
            const topCard = player.openCards[player.openCards.length - 1];  
            for (let i = 1; i <= game.playerCount; i++) {  
                const targetIdx = (game.currentPlayer + i) % game.playerCount;  
                const target = game.players[targetIdx];  
                  
                if (target.openCards.length > 0) {  
                    const targetTopCard = target.openCards[target.openCards.length - 1];  
                    if (canTransfer(topCard, targetTopCard)) {  
                        player.openCards.pop();  
                        target.openCards.push(topCard);  
                        log(`${player.name} также передаёт свою ${cardToString(topCard)} игроку ${target.name}`);  
                        break;  
                    }  
                }  
            }  
        }  
          
        updateDisplay();  
          
        if (game.deck.length > 0) {  
            setTimeout(() => {  
                if (game.currentPlayer === 0) {  
                    showMessage('Ваш ход! Берите карту из колоды.');  
                } else {  
                    aiRaskidka();  
                }  
            }, 800);  
        } else {  
            finishRaskidka();  
        }  
    }  
  
    function canTransferOwnCard(cardIndex, targetPlayerId) {  
        const player = game.players[0];  
        if (cardIndex < 0 || cardIndex >= player.openCards.length) return false;  
          
        const card = player.openCards[cardIndex];  
        const target = game.players[targetPlayerId];  
          
        if (target.openCards.length === 0) return false;  
          
        const topCard = target.openCards[target.openCards.length - 1];  
        return canTransfer(card, topCard);  
    }  
  
    function transferOwnCard(cardIndex, targetPlayerId) {  
        const player = game.players[0];  
        const target = game.players[targetPlayerId];  
          
        if (!canTransferOwnCard(cardIndex, targetPlayerId)) {  
            showMessage('Эту карту нельзя передать этому игроку!');  
            return;  
        }  
          
        const card = player.openCards[cardIndex];  
        player.openCards.splice(cardIndex, 1);  
        target.openCards.push(card);  
          
        log(`Вы передаёте свою ${cardToString(card)} игроку ${target.name}`);  
        updateDisplay();  
          
        // После передачи проверяем есть ли ещё карты для передачи  
        setTimeout(() => {  
            checkForMoreTransfers();  
        }, 500);  
    }  
  
    function checkForMoreTransfers() {  
        const player = game.players[0];  
          
        // Проверяем верхнюю открытую карту  
        if (player.openCards.length > 0) {  
            const topCard = player.openCards[player.openCards.length - 1];  
            const canTransferTop = canTransferToAnyPlayer(topCard);  
              
            if (canTransferTop !== -1) {  
                showMessage(`У вас есть ${cardToString(topCard)} которую можно передать! Кликните на подсвеченного игрока.`);  
                game.selectedCard = topCard;  
                game.selectedCardIndex = player.openCards.length - 1;  
                updateDisplay();  
                return;  
            }  
        }  
          
        // Если нет карт для передачи и нет выбранной карты из колоды - можно брать новую  
        if (!game.selectedCard && game.deck.length > 0) {  
            showMessage('Можете брать следующую карту из колоды.');  
        }  
    }  
  
    function canTransfer(card, topCard) {  
        const ranks = game.deckType === 36 ? ranks36 : ranks52;  
        const maxRank = ranks.length - 1; // индекс туза (8 для 36 карт, 12 для 52)  
          
        // Обычная передача: карта на 1 чин старше  
        if (card.value === topCard.value + 1) {  
            return true;  
        }  
          
        // Циклическая передача: младшая карта (2 или 6) на туза  
        if (topCard.value === maxRank && card.value === 0) {  
            return true;  
        }  
          
        return false;  
    }  
  
    function canTransferToAnyPlayer(card) {  
        // Проверяем можно ли передать карту хоть кому-то (по часовой стрелке)  
        for (let i = 1; i < game.playerCount; i++) {  
            const targetIdx = (game.currentPlayer + i) % game.playerCount;  
            const target = game.players[targetIdx];  
              
            if (target.openCards.length > 0) {  
                const topCard = target.openCards[target.openCards.length - 1];  
                if (canTransfer(card, topCard)) {  
                    return targetIdx; // возвращаем индекс первого подходящего игрока  
                }  
            }  
        }  
        return -1; // никому нельзя передать  
    }  
  
    function canTransferOwnTopCard() {  
        const player = game.players[0];  
        if (player.openCards.length === 0) return -1;  
          
        // КРИТИЧЕСКОЕ ПРАВИЛО: нельзя передать последнюю карту  
        if (player.openCards.length === 1) return -1;  
          
        const topCard = player.openCards[player.openCards.length - 1];  
        return canTransferToAnyPlayer(topCard);  
    }  
  
    function finishRaskidka() {  
        log('Раскидка завершена! Определение козыря...');  
          
        // Определение козыря  
        const lastCard = game.players[game.players.length - 1].openCards[0] ||   
                       { suit: '♥', rank: 'К' };  
          
        game.trumpSuit = lastCard.suit === '♠' ? '♥' : lastCard.suit;  
        game.trump = lastCard;  
          
        log(`Козырь: ${suitNames[game.trumpSuit]} (${game.trumpSuit})`);  
          
        // Все открытые карты в руку  
        for (let player of game.players) {  
            player.hand = player.hand.concat(player.openCards);  
            player.openCards = [];  
        }  
          
        game.phase = 'main';  
        game.currentPlayer = game.dealer;  
        updateDisplay();  
          
        setTimeout(() => {  
            if (game.currentPlayer === 0) {  
                showMessage('Ваш ход! Атакуйте следующего игрока.');  
            } else {  
                aiMainGame();  
            }  
        }, 2000);  
    }  
  
    function aiMainGame() {  
        const player = game.players[game.currentPlayer];  
          
        if (player.isOut) {  
            game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
            setTimeout(() => aiMainGame(), 500);  
            return;  
        }  
  
        // Проверяем нужно ли пропустить ход  
        if (shouldSkipTurn(game.currentPlayer)) {  
            log(`${player.name} пропускает ход (нет карт)`);  
            game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
            updateDisplay();  
              
            setTimeout(() => {  
                if (game.currentPlayer === 0) {  
                    game.playerMustAct = true;  
                    showMessage('Ваш ход!');  
                    updateButtons();  
                } else {  
                    aiMainGame();  
                }  
            }, 1000);  
            return;  
        }  
  
        if (game.tableCards.length === 0) {  
            // Атака  
            if (player.hand.length > 0) {  
                const card = player.hand[0];  
                player.hand.splice(0, 1);  
                game.tableCards.push(card);  
                log(`${player.name} атакует картой ${cardToString(card)}`);  
                checkOneCard(player);  
                  
                game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
            } else if (player.govno.length > 0) {  
                takeGovnoAI(player);  
                return;  
            } else {  
                player.isOut = true;  
                log(`${player.name} вышел из игры!`);  
                checkGameEnd();  
                return;  
            }  
        } else {  
            // Защита  
            const topCard = game.tableCards[game.tableCards.length - 1];  
            const defendCard = findDefendCard(player.hand, topCard);  
              
            if (defendCard) {  
                const idx = player.hand.indexOf(defendCard);  
                player.hand.splice(idx, 1);  
                game.tableCards.push(defendCard);  
                log(`${player.name} бьёт картой ${cardToString(defendCard)}`);  
                checkOneCard(player);  
                  
                game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
            } else {  
                // Взять нижнюю карту  
                const bottomCard = game.tableCards[0];  
                player.hand.push(bottomCard);  
                game.tableCards.splice(0, 1);  
                log(`${player.name} берёт карту ${cardToString(bottomCard)}`);  
                  
                // AI который взял карту пропускает ходы  
                game.skipPlayers.add(game.currentPlayer);  
                  
                // Если стол пуст - игрок ПОСЛЕ взявшего начинает атаку  
                if (game.tableCards.length === 0) {  
                    const nextAttacker = (game.currentPlayer + 1) % game.playerCount;  
                    game.currentPlayer = nextAttacker;  
                    game.skipPlayers.clear();  
                    log(`${game.players[nextAttacker].name} начинает новую атаку (игрок после взявшего)`);  
                } else {  
                    game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
                }  
            }  
        }  
          
        updateDisplay();  
          
        // Проверка отбоя  
        if (game.tableCards.length === game.playerCount) {  
            handleOtboi();  
        } else {  
            setTimeout(() => {  
                if (shouldSkipTurn(game.currentPlayer)) {  
                    log(`${game.players[game.currentPlayer].name} пропускает ход`);  
                    game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
                    updateDisplay();  
                    setTimeout(() => aiMainGame(), 500);  
                } else if (game.currentPlayer === 0) {  
                    game.playerMustAct = true;  
                    if (game.tableCards.length === 0) {  
                        showMessage('Ваш ход! Выберите карту для атаки.');  
                    } else {  
                        showMessage('Ваш ход! Отбивайтесь или берите нижнюю карту.');  
                    }  
                    updateButtons();  
                } else if (!game.waitingForOtboi) {  
                    aiMainGame();  
                }  
            }, 1000);  
        }  
    }  
  
    function checkGameEnd() {  
        const playersInGame = game.players.filter(p => !p.isOut).length;  
        if (playersInGame <= 1) {  
            // Игра окончена  
            const loser = game.players.find(p => !p.isOut);  
            if (loser) {  
                log(`${loser.name} - ПИДОР!`);  
                showWinModal(loser.name);  
            }  
        }  
    }  
  
    function showWinModal(loserName) {  
        document.getElementById('winMessage').textContent = `${loserName} - ПИДОР этой игры!`;  
        document.getElementById('winModal').classList.add('active');  
    }  
  
    function findDefendCard(hand, attackCard) {  
        const ranks = game.deckType === 36 ? ranks36 : ranks52;  
          
        for (let card of hand) {  
            if (canDefend(card, attackCard)) {  
                return card;  
            }  
        }  
        return null;  
    }  
  
    function canDefend(defendCard, attackCard) {  
        // Пику бьёт только пика  
        if (attackCard.suit === '♠') {  
            return defendCard.suit === '♠' && defendCard.value > attackCard.value;  
        }  
          
        // Козырь бьёт козырь  
        if (attackCard.suit === game.trumpSuit) {  
            return defendCard.suit === game.trumpSuit && defendCard.value > attackCard.value;  
        }  
          
        // Козырь бьёт некозырь  
        if (defendCard.suit === game.trumpSuit) {  
            return true;  
        }  
          
        // Та же масть  
        return defendCard.suit === attackCard.suit && defendCard.value > attackCard.value;  
    }  
  
    function getNextActivePlayer(startFrom) {  
        let nextPlayer = (startFrom + 1) % game.playerCount;  
        let attempts = 0;  
          
        // Ищем следующего активного игрока который не пропускает  
        while (attempts < game.playerCount) {  
            const player = game.players[nextPlayer];  
              
            // Игрок активен если: не вышел из игры и не пропускает ход  
            if (!player.isOut && !game.skipPlayers.has(nextPlayer)) {  
                return nextPlayer;  
            }  
              
            nextPlayer = (nextPlayer + 1) % game.playerCount;  
            attempts++;  
        }  
          
        // Если все пропускают, возвращаем следующего не вышедшего  
        nextPlayer = (startFrom + 1) % game.playerCount;  
        attempts = 0;  
        while (attempts < game.playerCount) {  
            if (!game.players[nextPlayer].isOut) {  
                return nextPlayer;  
            }  
            nextPlayer = (nextPlayer + 1) % game.playerCount;  
            attempts++;  
        }  
          
        return startFrom;  
    }  
  
    function shouldSkipTurn(playerId) {  
        const player = game.players[playerId];  
        // Пропускает если нет карт (в руке и говна) или в списке пропускающих  
        return (player.hand.length === 0 && player.govno.length === 0) || game.skipPlayers.has(playerId);  
    }  
  
    function checkOneCard(player) {  
        if (player.hand.length === 1 && !player.declaredOneCard) {  
            player.declaredOneCard = true;  
            log(`${player.name}: ОДНА КАРТА!`);  
        } else if (player.hand.length !== 1) {  
            player.declaredOneCard = false;  
        }  
    }  
  
    function takeGovnoAI(player) {  
        if (player.govno.length > 0) {  
            log(`${player.name}: БЕРУ ГОВНО!`);  
            player.hand = player.hand.concat(player.govno);  
            player.govno = [];  
            updateDisplay();  
        }  
    }  
  
    function drawCardFromDeck() {  
        if (game.phase !== 'raskidka') {  
            showMessage('Брать карты из колоды можно только во время раскидки!');  
            return;  
        }  
  
        if (game.currentPlayer !== 0) {  
            showMessage('Сейчас не ваш ход!');  
            return;  
        }  
  
        if (game.selectedCard) {  
            showMessage('Сначала положите текущую карту!');  
            return;  
        }  
  
        // Проверяем нужно ли передать свою верхнюю открытую карту  
        const ownTopTransfer = canTransferOwnTopCard();  
        if (ownTopTransfer !== -1) {  
            const player = game.players[0];  
            const topCard = player.openCards[player.openCards.length - 1];  
            const target = game.players[ownTopTransfer];  
            showMessage(`НЕЛЬЗЯ брать новую карту! Сначала передайте свою ${cardToString(topCard)} игроку ${target.name} (кликните на его открытые карты)!`);  
              
            // Подсвечиваем свою верхнюю карту для передачи  
            game.selectedCard = topCard;  
            game.selectedCardIndex = player.openCards.length - 1;  
            updateDisplay();  
            return;  
        }  
  
        if (game.deck.length === 0) {  
            showMessage('Колода пуста!');  
            finishRaskidka();  
            return;  
        }  
  
        const player = game.players[0];  
        const card = game.deck.pop();  
          
        log(`Вы берёте карту из колоды: ${cardToString(card)}`);  
          
        // Сохраняем карту как временную для выбора действия  
        game.selectedCard = card;  
        game.selectedCardIndex = -1; // -1 означает что это карта из колоды, не из открытых  
          
        // Проверяем можно ли передать карту кому-то (в приоритете)  
        const canTransferTarget = canTransferToAnyPlayer(card);  
          
        if (canTransferTarget !== -1) {  
            showMessage(`Вы взяли ${cardToString(card)}. ОБЯЗАТЕЛЬНО передайте карту первому подходящему игроку по часовой (подсвечен золотом)!`);  
        } else {  
            showMessage(`Вы взяли ${cardToString(card)}. Кликните на свои открытые карты чтобы положить себе.`);  
        }  
          
        updateDisplay();  
    }  
  
    function tryTransferCard(targetPlayerId) {  
        if (!game.selectedCard) {  
            showMessage('Сначала возьмите карту из колоды!');  
            return;  
        }  
  
        const target = game.players[targetPlayerId];  
        const player = game.players[0];  
          
        if (target.openCards.length === 0) {  
            showMessage('У этого игрока нет открытых карт для передачи!');  
            return;  
        }  
  
        const topCard = target.openCards[target.openCards.length - 1];  
          
        if (canTransfer(game.selectedCard, topCard)) {  
            // Проверяем откуда карта - из колоды или из своих открытых  
            if (game.selectedCardIndex >= 0) {  
                // Это своя открытая карта  
                player.openCards.splice(game.selectedCardIndex, 1);  
            }  
            // Иначе это карта из колоды (уже в game.selectedCard)  
              
            target.openCards.push(game.selectedCard);  
            log(`Вы передаёте ${cardToString(game.selectedCard)} игроку ${target.name}`);  
              
            game.selectedCard = null;  
            game.selectedCardIndex = -1;  
            updateDisplay();  
              
            // Проверяем есть ли ещё карты для передачи  
            setTimeout(() => {  
                checkForMoreTransfers();  
            }, 500);  
        } else {  
            const ranks = game.deckType === 36 ? ranks36 : ranks52;  
            showMessage(`Нельзя передать ${cardToString(game.selectedCard)} на ${cardToString(topCard)}. Карта должна быть на 1 чин старше (или младшая ${ranks[0]} на туза)!`);  
        }  
    }  
  
    function selectOwnCard(cardIndex) {  
        if (game.phase !== 'raskidka') return;  
        if (game.currentPlayer !== 0) return;  
        if (game.selectedCard) return; // уже есть выбранная карта  
          
        const player = game.players[0];  
        if (cardIndex !== player.openCards.length - 1) {  
            showMessage('Можно переложить только верхнюю открытую карту!');  
            return;  
        }  
          
        // КРИТИЧЕСКОЕ ПРАВИЛО: нельзя передать последнюю карту  
        if (player.openCards.length === 1) {  
            showMessage('НЕЛЬЗЯ передать последнюю карту! Это запрещено правилами.');  
            return;  
        }  
          
        const card = player.openCards[cardIndex];  
        const targetId = canTransferToAnyPlayer(card);  
          
        if (targetId === -1) {  
            showMessage('Эту карту некуда передать!');  
            return;  
        }  
          
        game.selectedCard = card;  
        game.selectedCardIndex = cardIndex;  
          
        const target = game.players[targetId];  
        showMessage(`Передайте ${cardToString(card)} игроку ${target.name} (кликните на его открытые карты)`);  
        updateDisplay();  
    }  
  
    function placeCardOnSelf() {  
        if (!game.selectedCard) {  
            showMessage('Сначала возьмите карту из колоды!');  
            return;  
        }  
  
        // Можно класть себе только карты из колоды, не свои открытые  
        if (game.selectedCardIndex >= 0) {  
            showMessage('Свои открытые карты можно только передавать другим игрокам!');  
            return;  
        }  
  
        // ПРОВЕРКА ПРИОРИТЕТА: если можно передать кому-то - НЕЛЬЗЯ положить себе  
        const canTransferTarget = canTransferToAnyPlayer(game.selectedCard);  
        if (canTransferTarget !== -1) {  
            const targetPlayer = game.players[canTransferTarget];  
            showMessage(`НЕЛЬЗЯ положить себе! Вы ОБЯЗАНЫ передать карту игроку ${targetPlayer.name} (первому подходящему по часовой)!`);  
            return;  
        }  
  
        const player = game.players[0];  
        const lastCard = player.openCards.length > 0 ? player.openCards[player.openCards.length - 1] : null;  
          
        player.openCards.push(game.selectedCard);  
        log(`Вы кладёте ${cardToString(game.selectedCard)} себе`);  
          
        // Проверка продолжения хода  
        let continuesTurn = false;  
        if (player.openCards.length >= 2) {  
            const last = player.openCards[player.openCards.length - 1];  
            const prevLast = player.openCards[player.openCards.length - 2];  
              
            const ranks = game.deckType === 36 ? ranks36 : ranks52;  
            const maxRank = ranks.length - 1;  
              
            if (last.value === prevLast.value + 1 ||   
                (prevLast.value === maxRank && last.value === 0)) {  
                continuesTurn = true;  
            }  
        } else {  
            continuesTurn = true;  
        }  
          
        game.selectedCard = null;  
        game.selectedCardIndex = -1;  
        updateDisplay();  
          
        if (continuesTurn && game.deck.length > 0) {  
            // Проверяем нужно ли передать верхнюю карту  
            checkForMoreTransfers();  
        } else if (game.deck.length > 0) {  
            log('Ваш ход окончен');  
            game.currentPlayer = (game.currentPlayer + 1) % game.playerCount;  
            updateDisplay();  
            setTimeout(() => aiRaskidka(), 1000);  
        } else {  
            finishRaskidka();  
        }  
    }  
  
    function performAction() {  
        // Логика для игрока  
    }  
  
    function takeBottomCard() {  
        if (game.phase !== 'main') {  
            showMessage('Эта кнопка работает только в основной игре!');  
            return;  
        }  
  
        if (game.currentPlayer !== 0) {  
            showMessage('Сейчас не ваш ход!');  
            return;  
        }  
  
        if (game.tableCards.length === 0) {  
            showMessage('На столе нет карт для взятия!');  
            return;  
        }  
  
        const player = game.players[0];  
        const bottomCard = game.tableCards[0];  
        player.hand.push(bottomCard);  
        game.tableCards.splice(0, 1);  
          
        log(`Вы берёте нижнюю карту: ${cardToString(bottomCard)}`);  
          
        // Игрок который взял карту пропускает все ходы до отбоя  
        game.skipPlayers.add(0);  
          
        game.selectedCard = null;  
        game.selectedCardIndex = -1;  
        game.playerMustAct = false;  
          
        // Если стол стал пустым после взятия  
        if (game.tableCards.length === 0) {  
            // ИСПРАВЛЕНИЕ: Игрок ПОСЛЕ того кто взял начинает новую атаку  
            // Если вы (игрок 0) взяли - атакует следующий по часовой (игрок 1)  
            const nextAttacker = (game.currentPlayer + 1) % game.playerCount;  
            game.currentPlayer = nextAttacker;  
            game.skipPlayers.clear(); // Очищаем список пропускающих  
              
            log(`${game.players[nextAttacker].name} начинает новую атаку (игрок после взявшего)`);  
              
            updateDisplay();  
            updateButtons();  
              
            setTimeout(() => {  
                if (game.currentPlayer === 0) {  
                    game.playerMustAct = true;  
                    showMessage('Вы взяли карту, теперь следующий игрок атакует.');  
                    updateButtons();  
                } else {  
                    aiMainGame();  
                }  
            }, 1000);  
        } else {  
            // Продолжаем по кругу, пропуская того кто взял  
            game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
              
            updateDisplay();  
            updateButtons();  
              
            setTimeout(() => {  
                if (shouldSkipTurn(game.currentPlayer)) {  
                    // Пропускаем  
                    game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
                    updateDisplay();  
                    setTimeout(() => aiMainGame(), 500);  
                } else if (game.currentPlayer === 0) {  
                    game.playerMustAct = true;  
                    showMessage('Ваш ход! Отбивайтесь или берите карту.');  
                    updateButtons();  
                } else {  
                    aiMainGame();  
                }  
            }, 1000);  
        }  
    }  
  
    function selectPlayerCard(cardIndex) {  
        if (game.phase !== 'main') return;  
        if (game.currentPlayer !== 0) return;  
          
        const player = game.players[0];  
          
        if (game.selectedCardIndex === cardIndex) {  
            // Отмена выбора  
            game.selectedCard = null;  
            game.selectedCardIndex = -1;  
            showMessage('Выбор отменён. Выберите карту снова или возьмите нижнюю карту.');  
        } else {  
            // Выбор карты  
            game.selectedCard = player.hand[cardIndex];  
            game.selectedCardIndex = cardIndex;  
              
            // Автоматически разыгрываем карту  
            setTimeout(() => playSelectedCard(), 100);  
        }  
          
        updateDisplay();  
        updateButtons();  
    }  
  
    function playSelectedCard() {  
        if (!game.selectedCard || game.selectedCardIndex === -1) {  
            showMessage('Сначала выберите карту!');  
            return;  
        }  
  
        const player = game.players[0];  
          
        if (game.tableCards.length === 0) {  
            // Атака  
            player.hand.splice(game.selectedCardIndex, 1);  
            game.tableCards.push(game.selectedCard);  
            log(`Вы атакуете картой ${cardToString(game.selectedCard)}`);  
              
            checkOneCard(player);  
              
            game.selectedCard = null;  
            game.selectedCardIndex = -1;  
            game.playerMustAct = false;  
            game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
              
            updateDisplay();  
              
            // Проверяем отбой и продолжаем игру  
            if (game.tableCards.length === game.playerCount) {  
                handleOtboi();  
            } else {  
                setTimeout(() => {  
                    if (shouldSkipTurn(game.currentPlayer)) {  
                        log(`${game.players[game.currentPlayer].name} пропускает ход`);  
                        game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
                        updateDisplay();  
                        setTimeout(() => {  
                            if (game.currentPlayer === 0) {  
                                game.playerMustAct = true;  
                                showMessage('Ваш ход! Отбивайтесь или берите карту.');  
                                updateButtons();  
                            } else {  
                                aiMainGame();  
                            }  
                        }, 500);  
                    } else if (game.currentPlayer === 0) {  
                        game.playerMustAct = true;  
                        showMessage('Ваш ход! Отбивайтесь или берите карту.');  
                        updateButtons();  
                    } else {  
                        aiMainGame();  
                    }  
                }, 1000);  
            }  
              
        } else {  
            // Защита  
            const topCard = game.tableCards[game.tableCards.length - 1];  
              
            if (canDefend(game.selectedCard, topCard)) {  
                player.hand.splice(game.selectedCardIndex, 1);  
                game.tableCards.push(game.selectedCard);  
                log(`Вы бьёте картой ${cardToString(game.selectedCard)}`);  
                  
                checkOneCard(player);  
                  
                game.selectedCard = null;  
                game.selectedCardIndex = -1;  
                game.playerMustAct = false;  
                game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
                  
                updateDisplay();  
                  
                // Проверяем отбой и продолжаем игру  
                if (game.tableCards.length === game.playerCount) {  
                    handleOtboi();  
                } else {  
                    setTimeout(() => {  
                        if (shouldSkipTurn(game.currentPlayer)) {  
                            log(`${game.players[game.currentPlayer].name} пропускает ход`);  
                            game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
                            updateDisplay();  
                            setTimeout(() => {  
                                if (game.currentPlayer === 0) {  
                                    game.playerMustAct = true;  
                                    showMessage('Ваш ход! Отбивайтесь или берите карту.');  
                                    updateButtons();  
                                } else {  
                                    aiMainGame();  
                                }  
                            }, 500);  
                        } else if (game.currentPlayer === 0) {  
                            game.playerMustAct = true;  
                            showMessage('Ваш ход! Отбивайтесь или берите карту.');  
                            updateButtons();  
                        } else {  
                            aiMainGame();  
                        }  
                    }, 1000);  
                }  
                  
            } else {  
                showMessage(`Карта ${cardToString(game.selectedCard)} не может побить ${cardToString(topCard)}!`);  
            }  
        }  
    }  
  
    function handleOtboi() {  
        game.waitingForOtboi = true;  
        log('ОТБОЙ! Карты убираются.');  
        showMessage('ОТБОЙ! Карты убираются со стола.');  
          
        setTimeout(() => {  
            // Игрок который положил последнюю карту (сделал отбой) начинает новую атаку  
            const oboiMaker = (game.currentPlayer - 1 + game.playerCount) % game.playerCount;  
              
            game.tableCards = [];  
            game.waitingForOtboi = false;  
            game.skipPlayers.clear(); // Очищаем список пропускающих после отбоя  
            game.currentPlayer = oboiMaker;  
              
            log(`${game.players[oboiMaker].name} сделал отбой и начинает новую атаку`);  
              
            updateDisplay();  
              
            setTimeout(() => {  
                // Проверяем может ли игрок атаковать  
                const attacker = game.players[game.currentPlayer];  
                if (attacker.hand.length === 0 && attacker.govno.length === 0) {  
                    // Игрок не может атаковать, пропускаем  
                    game.currentPlayer = getNextActivePlayer(game.currentPlayer);  
                    updateDisplay();  
                      
                    if (game.currentPlayer === oboiMaker) {  
                        checkGameEnd();  
                        return;  
                    }  
                      
                    setTimeout(() => aiMainGame(), 500);  
                } else if (game.currentPlayer === 0) {  
                    game.playerMustAct = true;  
                    showMessage('Вы сделали отбой! Начинайте новую атаку.');  
                    updateButtons();  
                } else {  
                    aiMainGame();  
                }  
            }, 500);  
        }, 1500);  
    }  
  
    function declareOneCard() {  
        const player = game.players[0];  
        if (player.hand.length === 1) {  
            player.declaredOneCard = true;  
            log('Вы объявляете: ОДНА КАРТА!');  
            showMessage('Объявлено: ОДНА КАРТА!');  
            updateButtons();  
        }  
    }  
  
    function updateButtons() {  
        const player = game.players[0];  
          
        // Кнопка для раскидки  
        const drawDeckBtn = document.getElementById('drawDeckBtn');  
        if (game.phase === 'raskidka' && game.currentPlayer === 0 && !game.selectedCard && game.deck.length > 0) {  
            drawDeckBtn.style.display = 'inline-block';  
        } else {  
            drawDeckBtn.style.display = 'none';  
        }  
          
        // Кнопка взятия нижней карты  
        const takeBottomBtn = document.getElementById('takeBottomBtn');  
        if (game.phase === 'main' && game.currentPlayer === 0 && game.tableCards.length > 0 &&   
            !game.waitingForOtboi && !shouldSkipTurn(0)) {  
            takeBottomBtn.style.display = 'inline-block';  
        } else {  
            takeBottomBtn.style.display = 'none';  
        }  
          
        // Кнопка "беру говно"  
        const takeGovnoBtn = document.getElementById('takeGovnoBtn');  
        if (game.phase === 'main' && player.hand.length === 0 && player.govno.length > 0) {  
            takeGovnoBtn.style.display = 'inline-block';  
        } else {  
            takeGovnoBtn.style.display = 'none';  
        }  
          
        // Кнопка "одна карта"  
        const declareOneCardBtn = document.getElementById('declareOneCardBtn');  
        if (game.phase === 'main' && player.hand.length === 1 && !player.declaredOneCard) {  
            declareOneCardBtn.style.display = 'inline-block';  
        } else {  
            declareOneCardBtn.style.display = 'none';  
        }  
    }  
  
    function passAction() {  
        // Пропустить  
    }  
  
    function takeGovno() {  
        const player = game.players[0];  
        if (player.govno.length > 0 && player.hand.length === 0) {  
            log('Вы: БЕРУ ГОВНО!');  
            player.hand = player.hand.concat(player.govno);  
            player.govno = [];  
            updateDisplay();  
            updateButtons();  
              
            // Продолжаем игру  
            if (game.phase === 'main' && game.tableCards.length > 0) {  
                showMessage('Вы взяли говно! Теперь действуйте.');  
            }  
        }  
    }  
  
    function cardToString(card) {  
        return `${card.rank}${card.suit}`;  
    }  
  
    function log(message) {  
        const logDiv = document.getElementById('gameLog');  
        const entry = document.createElement('div');  
        entry.className = 'log-entry';  
        entry.textContent = `[${new Date().toLocaleTimeString()}] ${message}`;  
        logDiv.insertBefore(entry, logDiv.firstChild);  
    }  
  
    function showMessage(text) {  
        const msgDiv = document.getElementById('message');  
        msgDiv.textContent = text;  
        msgDiv.style.display = 'block';  
    }  
  
    function updateDisplay() {  
        // Обновление информации о игре  
        document.getElementById('gamePhase').textContent =   
            game.phase === 'raskidka' ? 'Раскидка' :   
            game.phase === 'main' ? 'Основная игра' : 'Финал';  
          
        document.getElementById('trumpDisplay').innerHTML =   
            game.trumpSuit ? `<span class="trump-indicator">${suitNames[game.trumpSuit]} ${game.trumpSuit}</span>` : '-';  
          
        document.getElementById('currentPlayer').textContent =   
            game.players[game.currentPlayer]?.name || '-';  
  
        // Обновление колоды  
        const deckStack = document.getElementById('deckStack');  
        deckStack.innerHTML = '';  
        const deckCount = game.deck.length;  
          
        if (game.phase === 'raskidka' && game.currentPlayer !== 0) {  
            deckStack.classList.add('disabled');  
        } else {  
            deckStack.classList.remove('disabled');  
        }  
          
        if (deckCount > 0) {  
            for (let i = 0; i < Math.min(3, deckCount); i++) {  
                deckStack.innerHTML += '<div class="card back"></div>';  
            }  
        } else {  
            deckStack.innerHTML = '<div style="color: rgba(255,255,255,0.5); font-style: italic;">Пусто</div>';  
        }  
        document.getElementById('deckCount').textContent = `${deckCount} карт`;  
  
        // Показать выбранную карту  
        if (game.selectedCard && game.phase === 'raskidka') {  
            const msgDiv = document.getElementById('message');  
            msgDiv.innerHTML = `Взятая карта: ${createCardHTML(game.selectedCard, false)}<br>Кликните на игрока для передачи или на свои открытые карты`;  
            msgDiv.style.display = 'block';  
        }  
  
        // Обновление игроков  
        const playersArea = document.getElementById('playersArea');  
        playersArea.innerHTML = '';  
          
        for (let player of game.players) {  
            const playerDiv = document.createElement('div');  
            playerDiv.className = `player ${player.id === game.currentPlayer ? 'active' : ''} ${player.isOut ? 'out' : ''}`;  
              
            let html = `  
                <div class="player-header">  
                    <span class="player-name">${player.name}</span>  
                    <span class="cards-count">Карт: ${player.hand.length}</span>  
                </div>  
            `;  
  
            // Открытые карты (во время раскидки)  
            if (game.phase === 'raskidka' && player.openCards.length > 0) {  
                html += '<div style="margin: 10px 0;"><strong>Открытые карты:</strong></div>';  
                  
                // Для игрока 0 - показываем карты и делаем верхнюю кликабельной  
                if (player.id === 0) {  
                    html += `<div class="player-cards" id="openCards0">`;  
                    for (let i = 0; i < player.openCards.length; i++) {  
                        const card = player.openCards[i];  
                        const isTopCard = (i === player.openCards.length - 1);  
                          
                        // Проверяем можно ли передать верхнюю карту  
                        let isSelected = false;  
                        if (game.selectedCard && game.selectedCardIndex === i) {  
                            isSelected = true;  
                        }  
                          
                        // Делаем верхнюю карту кликабельной если её можно передать  
                        // НО НЕЛЬЗЯ передать последнюю карту (если это единственная)  
                        const isLastCard = (player.openCards.length === 1);  
                        const canTransferThis = isTopCard && !game.selectedCard && !isLastCard && canTransferToAnyPlayer(card) !== -1;  
                        const cardClass = isSelected ? 'selected' : '';  
                        const onclick = (isTopCard && !game.selectedCard && !isLastCard) ? `onclick="selectOwnCard(${i})"` : '';  
                        const cursorStyle = canTransferThis ? 'cursor: pointer;' : '';  
                          
                        const color = (card.suit === '♥' || card.suit === '♦') ? 'red' : 'black';  
                        html += `  
                            <div class="card ${cardClass}" ${onclick} style="${cursorStyle}">  
                                <div class="card-rank ${color}">${card.rank}</div>  
                                <div class="card-suit ${color}">${card.suit}</div>  
                                <div class="card-rank ${color}">${card.rank}</div>  
                            </div>  
                        `;  
                    }  
                    html += '</div>';  
                } else {  
                    // Для других игроков  
                    // Проверяем является ли этот игрок ПЕРВЫМ подходящим для передачи  
                    let isFirstTransferable = false;  
                    if (game.selectedCard && game.selectedCardIndex !== undefined) {  
                        const firstTarget = canTransferToAnyPlayer(game.selectedCard);  
                        isFirstTransferable = (firstTarget === player.id);  
                    }  
                      
                    const transferableClass = isFirstTransferable ? 'transferable' : '';  
                      
                    html += `<div class="player-cards ${transferableClass}" id="openCards${player.id}">`;  
                    for (let card of player.openCards) {  
                        html += createCardHTML(card, false);  
                    }  
                    html += '</div>';  
                }  
            }  
  
            // Карты в руке  
            if (player.hand.length > 0) {  
                html += '<div style="margin: 10px 0;"><strong>В руке:</strong></div>';  
                html += '<div class="player-cards" id="playerHand' + player.id + '">';  
                  
                // Показываем карты только для игрока 0  
                if (player.id === 0) {  
                    for (let i = 0; i < player.hand.length; i++) {  
                        const card = player.hand[i];  
                        const isSelected = (game.phase === 'main' && game.selectedCardIndex === i);  
                        html += createCardHTML(card, false, isSelected, i);  
                    }  
                } else {  
                    for (let i = 0; i < player.hand.length; i++) {  
                        html += '<div class="card back"></div>';  
                    }  
                }  
                  
                html += '</div>';  
            }  
  
            // Говно (закрытые карты)  
            if (player.govno.length > 0) {  
                html += '<div style="margin: 10px 0;"><strong>Говно:</strong></div>';  
                html += '<div class="govno-cards">';  
                for (let i = 0; i < player.govno.length; i++) {  
                    html += '<div class="card back" style="width: 40px; height: 60px;"></div>';  
                }  
                html += '</div>';  
            }  
              
            playerDiv.innerHTML = html;  
            playersArea.appendChild(playerDiv);  
  
            // Добавляем обработчик для клика на свои открытые карты (чтобы положить карту из колоды)  
            if (player.id === 0 && game.phase === 'raskidka' && game.selectedCard && game.selectedCardIndex === -1) {  
                setTimeout(() => {  
                    const openCardsDiv = document.getElementById('openCards0');  
                    if (openCardsDiv) {  
                        // Добавляем обработчик клика на всю область (для размещения карты из колоды)  
                        openCardsDiv.style.border = '2px dashed #4CAF50';  
                        openCardsDiv.style.cursor = 'pointer';  
                        const oldOnclick = openCardsDiv.onclick;  
                        openCardsDiv.onclick = (e) => {  
                            // Если клик на карту - пусть обрабатывается её обработчик  
                            if (e.target.classList.contains('card')) return;  
                            placeCardOnSelf();  
                        };  
                    }  
                }, 0);  
            }  
  
            // Добавляем обработчик для передачи другим игрокам  
            if (game.phase === 'raskidka' && game.selectedCard && player.id !== 0 && player.openCards.length > 0) {  
                setTimeout(() => {  
                    const openCardsDiv = document.getElementById('openCards' + player.id);  
                    if (openCardsDiv) {  
                        openCardsDiv.onclick = () => tryTransferCard(player.id);  
                    }  
                }, 0);  
            }  
        }  
  
        // Обновление стола  
        const tableDiv = document.getElementById('tableCards');  
        tableDiv.innerHTML = '';  
        if (game.tableCards.length === 0) {  
            tableDiv.innerHTML = '<div style="color: rgba(255,255,255,0.5); font-style: italic;">Пусто</div>';  
        } else {  
            for (let card of game.tableCards) {  
                tableDiv.innerHTML += createCardHTML(card, false);  
            }  
        }  
  
        // Обновление кнопок  
        updateButtons();  
    }  
  
    function createCardHTML(card, isBack, isSelected = false, cardIndex = -1) {  
        if (isBack) {  
            return '<div class="card back"></div>';  
        }  
          
        const color = (card.suit === '♥' || card.suit === '♦') ? 'red' : 'black';  
        const selectedClass = isSelected ? 'selected' : '';  
        const onclick = (game.phase === 'main' && cardIndex >= 0) ? `onclick="selectPlayerCard(${cardIndex})"` : '';  
          
        return `  
            <div class="card ${selectedClass}" ${onclick}>  
                <div class="card-rank ${color}">${card.rank}</div>  
                <div class="card-suit ${color}">${card.suit}</div>  
                <div class="card-rank ${color}">${card.rank}</div>  
            </div>  
        `;  
    }  
  
    function selectCard(element) {  
        // Логика выбора карты игроком  
    }  
  
    // Инициализация  
    updateDisplay();  
</script>  
```  
  
</body>  
</html>  
