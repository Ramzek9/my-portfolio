<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>vimerd9</title>
<style>
body {
    font-family: Arial;
    background: #f1f2f8;
    margin: 20px;
    color: #333;
}
header, section {
    background: white;
    padding: 18px;
    margin-bottom: 15px;
    border-radius: 10px;
}
h2 {
    color: black;
}

nav a {
    margin: 5px;
    color: black;
}
input, select {
    padding: 10px;
    margin: 5px;
    max-width: 100%;
}
button {
    background: black;
    color: white;
    padding: 9px;
    border: 0;
    border-radius: 5px;
    cursor: pointer;
    margin: 4px;
}
.box {
    background: #f1f2ff;
    padding: 10px;
    margin: 10px 0;
    border-radius: 8px;
}
.done {
    text-decoration: line-through;
    color: black;
}
@media (max-width: 600px) {
    body {
        margin: 8px;
    }
}
#myhref {
display: flex;
flex-wrap: wrap;
gap: 10px;
margin-top: 15px;
}

#myhref a {
text-decoration: none;
color: #333333;
background-color: transparent;
border: 1px solid #888888;
padding: 8px 16px;
border-radius: 5px;
font-size: 14px;
transition: all 0.2s ease;
}
#myhref a:hover {
    background-color: #3c00ff;
}

#vime {
    background-color: black;
    color:white;
    padding: 16px;
    border-radius: 8px;
    max-width: fit-content;
}
</style>
</head>

<body>
<header>
    <h1 id="vime">vimerd</h1>
    <h3 id="pu">планировщик времени и задач</h3>
    <nav id="myhref">
        <a href="#home">главная</a>
        <a href="#tasks">задачи</a>
        <a href="#stats">статистика</a>
        <a href="#timer">таймер</a>
        <a href="#tips">советы</a>
        <a href="#contact">контакты</a>
    </nav>
</header>

<section id="home">
    <h2>планируй выполняй отдыхай</h2>
    <p>организуй своё время и достигай целей</p>
    <h2 id="clock"></h2>
</section>

<section id="tasks">
    <h2>планировщик задач</h2>
    <input id="taskName" placeholder="Название задачи">

    <select id="category">
        <option>учёба</option>
        <option>работа</option>
        <option>спорт</option>
        <option>отдых</option>
        <option>другое</option>
    </select>

    <select id="priority">
        <option>средний</option>
        <option>высокий</option>
        <option>низкий</option>
    </select>

    <button id="butson" onclick="addTask()"добавить>добавить</button>
    <button id="cancel" onclick="cancelEdit()" hidden>Отмена</button>

    <ul id="taskList"></ul>
</section>

<section id="stats">
    <h2>статистика</h2>

    <p>всего задач: <span id="total">0</span></p>
    <p>выполнено: <span id="completed">0</span></p>
    <p>прогресс: <span id="progress">0</span>%</p>

    <div class="box" id="progressText">
        начни выполнять задачи
    </div>
</section>

<section>
    <h2>калькулятор времени</h2>

    <p>учёба / работа</p>
    <input type="number" id="study" value="6" min="0">
    <p>отдых</p>
    <input type="number" id="rest" value="3" min="0">
    <p>развлечения</p>
    <input type="number" id="fun" value="2" min="0">
    <button onclick="calculate()">рассчитать</button>
    <p id="result"></p>
</section>

<section id="timer">
    <h2>таймер</h2>
    <p id="mode">работа</p>
    <h1 id="time">25:00</h1>

    <button onclick="startTimer()">старт</button>
    <button onclick="pauseTimer()">пауза</button>
    <button onclick="resetTimer()">сброс</button>
</section>

<section id="tips">
    <h2>советы</h2>

    <div class="box">
        <b>таймер</b>
        <p>25 минут работы и 5 минут отдыха.</p>
    </div>

    <div class="box">
        <b>правило 80/20</b>
        <p>сначала делай важные задачи.</p>
    </div>

    <div class="box">
        <b>список дел</b>
        <p>Записывай задачи на день.</p>
    </div>

    <div class="box">
        <b>GTD</b>
        <p>разделяй большие задачи на маленькие.</p>
    </div>
</section>

<section id="contact">
    <h2>обратная связь</h2>
    <p>телефон: +7 747 700 7559</p>
    <a href="tel:+77477007559">
        <button id="but">позвонить</button>
    </a>
    <p>Telegram: @stegsid_yaks</p>
    <a href="https://t.me/stegsid_yaks" target="_blank">
        <button id="butt">написать</button>
    </a>
</section>

<script>
let tasks = [];
let editIndex = -1;

function clock() {
    document.getElementById("clock").textContent =
        new Date().toLocaleString("ru-RU");
}

setInterval(clock, 1000);
clock();

function addTask() {
    let name = document.getElementById("taskName").value.trim();
    let category = document.getElementById("category").value;
    let priority = document.getElementById("priority").value;

    if (name == "") {
        alert("введите задачу");
        return;
    }

    if (editIndex == -1) {
        tasks.push({
            name: name,
            category: category,
            priority: priority,
            done: false
        });
    } else {
        tasks[editIndex].name = name;
        tasks[editIndex].category = category;
        tasks[editIndex].priority = priority;
        editIndex = -1;
        document.getElementById("cancel").hidden = true;
    }

    document.getElementById("taskName").value = "";
    showTasks();
}

function showTasks() {
    let list = document.getElementById("taskList");
    list.innerHTML = "";

    tasks.forEach(function(t, i) {
        let li = document.createElement("li");

        let check = document.createElement("input");
        check.type = "checkbox";
        check.checked = t.done;

        check.onchange = function() {
            t.done = check.checked;
            showTasks();
        };

        let text = document.createElement("span");
        text.textContent = t.name + " | " + t.category + " | " + t.priority;

        if (t.done) {
            text.className = "done";
        }

        let edit = document.createElement("button");
        edit.textContent = "изменить";

        edit.onclick = function() {
            document.getElementById("taskName").value = t.name;
            document.getElementById("category").value = t.category;
            document.getElementById("priority").value = t.priority;
            editIndex = i;
            document.getElementById("cancel").hidden = false;
        };

        let remove = document.createElement("button");
        remove.textContent = "удалить";

        remove.onclick = function() {
            tasks.splice(i, 1);
            showTasks();
        };

        li.append(check, text, edit, remove);
        list.appendChild(li);
    });

    statistics();
}

function cancelEdit() {
    editIndex = -1;
    document.getElementById("taskName").value = "";
    document.getElementById("cancel").hidden = true;
}

function statistics() {
    let done = tasks.filter(t => t.done).length;
    let percent = tasks.length ?
        Math.round(done / tasks.length * 100) : 0;

    document.getElementById("total").textContent = tasks.length;
    document.getElementById("completed").textContent = done;
    document.getElementById("progress").textContent = percent;
    document.getElementById("progressText").textContent =
        "Выполнено " + percent + "% задач";
}

function calculate() {
    let s = Number(document.getElementById("study").value);
    let r = Number(document.getElementById("rest").value);
    let f = Number(document.getElementById("fun").value);
    let total = s + r + f;

    let result = document.getElementById("result");

    if ([s, r, f].some(x => x < 0) || total == 0 || total > 24) {
        result.textContent = "Проверь введённые часы!";
        return;
    }

    result.textContent = "Всего: " + total +
        " часов. учёба и работа: " +
        Math.round(s / total * 100) + "%";
}

let seconds = 1500;
let timer = null;
let work = true;

function showTime() {
    let min = Math.floor(seconds / 60);
    let sec = seconds % 60;

    document.getElementById("time").textContent =
        min + ":" + String(sec).padStart(2, "0");
}

function startTimer() {
    if (timer != null) return;

    timer = setInterval(function() {
        seconds--;
        showTime();

        if (seconds <= 0) {
            pauseTimer();

            alert(work ? "работа закончена! Отдыхай." :
                "Перерыв закончен!");

            work = !work;
            seconds = work ? 1500 : 300;

            document.getElementById("mode").textContent =
                work ? "работа" : "перерыв";

            showTime();
        }
    }, 1000);
}

function pauseTimer() {
    clearInterval(timer);
    timer = null;
}

function resetTimer() {
    pauseTimer();
    work = true;
    seconds = 1500;

    document.getElementById("mode").textContent = "работа";
    showTime();
}

showTasks();
showTime();
</script>
</body>
</html>
