<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Incremental Game</title>
<style>
  body {
    background: #111;
    color: #fff;
    font-family: system-ui, sans-serif;
    text-align: center;
    padding: 20px;
  }
  h1 { margin-bottom: 10px; }
  #money {
    font-size: 32px;
    margin-bottom: 20px;
  }
  #click-btn {
    width: 180px;
    height: 180px;
    border-radius: 50%;
    border: 4px solid #ffcc66;
    background: radial-gradient(circle at 30% 30%, #ffe6a3, #ffb347);
    cursor: pointer;
    font-size: 22px;
    font-weight: bold;
    color: #5a3200;
    transition: transform 0.05s;
  }
  #click-btn:active {
    transform: scale(0.95);
  }
  #shop {
    margin-top: 30px;
    width: 350px;
    max-width: 90vw;
    margin-left: auto;
    margin-right: auto;
    background: #1a1a1a;
    padding: 10px;
    border-radius: 8px;
    border: 1px solid #333;
  }
  .item {
    display: flex;
    justify-content: space-between;
    padding: 10px;
    border-bottom: 1px solid #222;
    cursor: pointer;
  }
  .item.disabled {
    opacity: 0.4;
    cursor: default;
  }
  .item:last-child {
    border-bottom: none;
  }
  .left {
    text-align: left;
  }
  .right {
    text-align: right;
  }
</style>
</head>
<body>

<h1>Incremental Game</h1>
<div id="money">Money: 0</div>

<button id="click-btn">CLICK</button>

<div id="shop">
  <div class="item" data-id="worker">
    <div class="left">
      <div><strong>Worker</strong></div>
      <div>+1 money/sec</div>
    </div>
    <div class="right">
      Cost: <span class="cost">20</span><br>
      Owned: <span class="owned">0</span>
    </div>
  </div>

  <div class="item" data-id="factory">
    <div class="left">
      <div><strong>Factory</strong></div>
      <div>+10 money/sec</div>
    </div>
    <div class="right">
      Cost: <span class="cost">150</span><br>
      Owned: <span class="owned">0</span>
    </div>
  </div>

  <div class="item" data-id="lab">
    <div class="left">
      <div><strong>Research Lab</strong></div>
      <div>+50 money/sec</div>
    </div>
    <div class="right">
      Cost: <span class="cost">1000</span><br>
      Owned: <span class="owned">0</span>
    </div>
  </div>
</div>

<script>
let money = 0;
let moneyPerClick = 1;

const upgrades = {
  worker:  { baseCost: 20,   amount: 0, mps: 1 },
  factory: { baseCost: 150,  amount: 0, mps: 10 },
  lab:     { baseCost: 1000, amount: 0, mps: 50 }
};

const moneyEl = document.getElementById("money");
const clickBtn = document.getElementById("click-btn");
const items = document.querySelectorAll(".item");

function getCost(id) {
  const u = upgrades[id];
  return Math.floor(u.baseCost * Math.pow(1.15, u.amount));
}

function totalMPS() {
  let mps = 0;
  for (const id in upgrades) {
    mps += upgrades[id].amount * upgrades[id].mps;
  }
  return mps;
}

function updateUI() {
  moneyEl.textContent = "Money: " + Math.floor(money);

  items.forEach(item => {
    const id = item.dataset.id;
    const cost = getCost(id);
    item.querySelector(".cost").textContent = cost;
    item.querySelector(".owned").textContent = upgrades[id].amount;

    if (money >= cost) item.classList.remove("disabled");
    else item.classList.add("disabled");
  });
}

clickBtn.addEventListener("click", () => {
  money += moneyPerClick;
  updateUI();
});

items.forEach(item => {
  item.addEventListener("click", () => {
    const id = item.dataset.id;
    const cost = getCost(id);
    if (money >= cost) {
      money -= cost;
      upgrades[id].amount++;
      updateUI();
    }
  });
});

setInterval(() => {
  money += totalMPS() / 10;
  updateUI();
}, 100);

updateUI();
</script>

</body>
</html>
