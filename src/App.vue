<script setup>
let counter = 0;
    let Token = 0;
    let increment = 1;
    let autoincrement = 0;
    let autoButton = document.getElementById('autoclick');
    let autoTimer = null;
    let critChance = 0;
    let maxHp = 2;
    let currentHp = maxHp;
    let monsterIndex = 0;
    let level = 1;
    let prices = [{ price1: 10 }, { price2: 10 }, { price3: 50 }];
    const monsters = ["monster1.svg", "monster2.svg", "monster3.svg", "monster4.svg", "monster5.svg"];
    const H = x => (x >= 0 ? 1 : 0);


    function nextMonster() {
      if (monsterIndex < monsters.length - 1) {
        monsterIndex++;
      } else {
        monsterIndex = monsters.length - 1;
      }
      document.getElementById('monster').src = monsters[monsterIndex];
    }
    async function connectPhantom() {
      if (!window.solana || !window.solana.isPhantom) {
        alert("Phantom не установлен!");
        return;
      }
      const resp = await window.solana.connect();
      console.log("Адрес:", resp.publicKey.toString());
    }

    document.getElementById("btn-phantom").addEventListener("click", connectPhantom);
    const clickBtn = document.getElementById('clickBtn');
    const upgrade = document.getElementById('upgrade');
    const autoclick = document.getElementById('autoclick');
    const counterDisplay = document.getElementById('count');
    const hpBar = document.getElementById('hpBar');
    const monsterLevel = document.getElementById('level');
    const FarmToken = document.getElementById('FarmToken');
    const Sales = document.getElementById('Sales');


    function updateHpBar() {
      let percent = (currentHp / maxHp) * 100;
      hpBar.style.width = percent + "%";
      updateText();
    }

    clickBtn.addEventListener('click', function () {
      let earned = increment;
      if (Math.random() < critChance) {
        earned = 10 * increment;
      }
      counter = counter + earned;
      currentHp = currentHp - earned;

      if (currentHp <= 0) {
        level++;
        nextMonster();
        maxHp = 2 * maxHp * H(6 - level) + Math.round(Math.sqrt(2) * maxHp * H(level - 6));
        currentHp = maxHp;
        if (Math.random() < 0.5) {
          Token++;
        }
      }
      counterDisplay.textContent = counter;
      updateHpBar();
    });

  clickBtn.addEventListener('click', function(e) {

  const kickImg = document.createElement('img');
  kickImg.src = 'Kick.svg';
  kickImg.style.position = 'absolute';
  kickImg.style.width = '40px'; 
  kickImg.style.pointerEvents = 'none'; 
  kickImg.style.left = e.pageX - 20 + 'px'; 
  kickImg.style.top = e.pageY - 20 + 'px';
  document.body.appendChild(kickImg);
  setTimeout(() => {
    kickImg.remove();
  }, 100);
});

    upgrade.addEventListener('click', function () {
      if (counter >= prices[0].price1) {
        counter = counter - prices[0].price1;
        increment++;
        prices[0].price1 += prices[0].price1;
        updateText();
        counterDisplay.textContent = counter;
      }
    })

    autoButton.addEventListener('click', function () {
      if (counter >= prices[1].price2) {
        counter = counter - prices[1].price2;
        autoincrement++;
        prices[1].price2 += prices[1].price2;
        updateText();
        counterDisplay.textContent = counter;
        if (autoTimer === null) {
          autoTimer = setInterval(function () {
            counter += autoincrement;
            counterDisplay.textContent = counter;
          }, 1000);
        }

      }
    });


    crit.addEventListener('click', function () {
      if (counter >= prices[2].price3) {
        counter = counter - prices[2].price3;
        if (critChance === 0) {
          critChance = 0.5;
        }
        else {
          critChance = critChance + 0.01
        }
        prices[2].price3 = prices[2].price3 + 100;
        updateText();
        counterDisplay.textContent = counter;
      }
    })

    Sales.addEventListener('click', function () {
      if (Token >= 1) {
        Token -= 1;
        prices.forEach((el, index) => {
          el[`price${index + 1}`] = Math.round(el[`price${index + 1}`] * 0.9);
        });
      }
      updateText();
    });

    function updateText() {
      upgrade.textContent = `Улучшение (цена ${prices[0].price1})`;
      autoclick.textContent = `Фарм (цена ${prices[1].price2})`;
      crit.textContent = `Крит Шанс. ${100 * critChance}% (Цена ${prices[2].price3})`;
      hpProgress.textContent = `${currentHp}/${maxHp}`;
      monsterLevel.textContent = `${level}`;
      FarmToken.textContent = `${Token}`;
      Sales.textContent = `Уменьшение цены 1`;
    }
    updateText();</script>

<template>
 <div class="body"
  style="background-color: antiquewhite;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh; 
  margin: 0;">

  <header style="position: fixed;
    top: 0;
    text-align: center;
    display: flex;
    justify-content: center; 
    gap: 60px; 
    width: 600px;
    background: rgb(190, 97, 34); 
    font-weight: bold; 
    font-size: 18px;
    border-bottom-left-radius: 10px;
    border-bottom-right-radius: 10px;
    ">
    <p>Золото: <span id="count">0</span></p>
    <p>FarmToken: <span id="FarmToken">0</span></p>
    <p>Уровень: <span id="level"></span></p>
    <div>

      <button id="btn-phantom">connect</button>
    </div>
  </header>
  <div style="display:flex; flex-direction: column; align-items: center; margin-top: 50px;">
    <button id="clickBtn" style="background:none; border:none; padding: 0; cursor:pointer;">
      <img id="monster" src="/monster1.svg" style="pointer-events:auto; width: 350px;"></img>
    </button>
    <div id="hpContainer"
      style="width: 250px; height: 20px; margin-top: 150px; background: #555; position: relative; border: 2px solid #222;">
      <div id="hpBar" style="width: 100%; 
      height: 100%; 
      background:  #dd073d; 
      transition: width 0.2s;
      text-align: center;">
        <div id="hpProgress" style="position: absolute; text-align: center; width: 100%;"></div>
      </div>
    </div>
    <div style="display:flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin-top: 20px;">
      <button id="autoclick" class="game-btn">Фарм</button>
      <button id="upgrade" class="game-btn">Улучшение</button>
      <button id="crit" class="game-btn">Крит Шанс</button>
      <button id="Sales" class="game-btn"></button>

    </div>

  </div>


</div>
</template>

<style scoped>
 .body {
    background-image: url('background.jpg');
    background-size: cover;
  }

  #clickBtn img {
    height: 300px;
    width: auto;
  }

  #clickBtn img {
    transition: transform 0.1s;
  }

  #clickBtn:active img {
    transform: scale(0.975);
    filter: brightness(80%);
  }

  .game-btn {
  background: linear-gradient(145deg, #4a90e2, #357ABD); 
  color: #fff;
  font-weight: bold;
  border: none;
  border-radius: 12px; 
  padding: 12px 24px;
  cursor: pointer;
  box-shadow: 0 5px 15px rgba(0,0,0,0.3);
  transition: all 0.2s ease;
  font-size: 16px;
}


.game-btn:hover {
  background: linear-gradient(145deg, #5aa0f2, #478ad1);
  box-shadow: 0 7px 20px rgba(0,0,0,0.4);
  transform: scale(1.05);
}


.game-btn:active {
  transform: scale(0.95);
  box-shadow: 0 3px 10px rgba(0,0,0,0.2);
}
</style>
