<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>EduSol SPA</title>

<link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>

<style>

:root{
    --bg:#4da3ff;
    --text:#ffffff;
    --panel:#ffffff;
    --panelText:#222;
}

body.dark{
    --bg:#071c33;
    --text:#ffffff;
    --panel:#1d1d1d;
    --panelText:#fff;
}

body{
    margin:0;
    overflow-x:hidden;
    background:linear-gradient(135deg,#4da3ff,#87ceeb);
    color:var(--text);
    font-family:Arial, Helvetica, sans-serif;
}

/* =========================
   MENU
========================= */

#mainMenu{
    width:100%;
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.sun-container{
    position:relative;
    width:700px;
    height:700px;
}

/* =========================
   SOL
========================= */

.sun{
    position:absolute;
    top:50%;
    left:50%;
    transform:translate(-50%,-50%);
    width:240px;
    height:240px;
    border-radius:50%;
    background:radial-gradient(circle,#ffe600,#ffb700);
    box-shadow:
        0 0 30px #ffea00,
        0 0 60px #ffd500,
        0 0 100px #ffbb00;
    z-index:5;
    display:flex;
    justify-content:center;
    align-items:center;
}

/* =========================
   CARA
========================= */

.face{
    position:relative;
    width:120px;
    height:120px;
}

.eye{
    width:18px;
    height:18px;
    background:#000;
    border-radius:50%;
    position:absolute;
    top:30px;
}

.eye.left{
    left:20px;
}

.eye.right{
    right:20px;
}

.smile{
    width:70px;
    height:35px;
    border-bottom:6px solid #000;
    border-radius:0 0 80px 80px;
    position:absolute;
    bottom:20px;
    left:25px;
}

/* =========================
   RAYOS
========================= */

.ray{
    position:absolute;
    width:190px;
    height:60px;
    background:linear-gradient(90deg,#ffd000,#ffae00);
    clip-path:polygon(0 50%,20% 0,100% 0,100% 100%,20% 100%);
    cursor:pointer;
    display:flex;
    justify-content:center;
    align-items:center;
    font-weight:bold;
    color:#222;
    text-align:center;
    padding-left:20px;
    box-shadow:0 0 20px rgba(255,200,0,.8);
    transition:0.3s;
}

.ray:hover{
    filter:brightness(1.1);
}

.r1{
    top:50%;
    right:-40px;
    transform:translateY(-50%);
}

.r2{
    top:-20px;
    left:50%;
    transform:translateX(-50%) rotate(-90deg);
}

.r3{
    top:50%;
    left:-40px;
    transform:translateY(-50%) rotate(180deg);
}

.r4{
    bottom:-20px;
    left:50%;
    transform:translateX(-50%) rotate(90deg);
}

.r5{
    top:80px;
    right:20px;
    transform:rotate(-45deg);
}

/* =========================
   MODULOS
========================= */

.module{
    display:none;
    min-height:100vh;
    padding:30px;
}

.activeModule{
    display:block;
}

.panel{
    background:var(--panel);
    color:var(--panelText);
    border-radius:20px;
    padding:30px;
    box-shadow:0 0 20px rgba(0,0,0,.3);
}

.backBtn{
    margin-bottom:20px;
}

.toggleMode{
    position:absolute;
    top:20px;
    right:20px;
    z-index:999;
}

/* =========================
   SOPA
========================= */

.grid{
    display:grid;
    grid-template-columns:repeat(10,45px);
    gap:3px;
    justify-content:center;
    margin:auto;
}

.cell{
    width:45px;
    height:45px;
    background:#f2f2f2;
    border:2px solid #ccc;
    display:flex;
    justify-content:center;
    align-items:center;
    cursor:pointer;
    font-weight:bold;
    color:#000;
    user-select:none;
}

.selected{
    background:#ffdd57;
}

.found{
    background:#00c853 !important;
    color:#fff;
}

/* =========================
   QUIZ
========================= */

.option{
    cursor:pointer;
    transition:.3s;
}

.option:hover{
    transform:scale(1.03);
}

/* =========================
   SNAKE
========================= */

canvas{
    background:#111;
    border:5px solid #fff;
    display:block;
    margin:auto;
    width:100%;
    max-width:500px;
}

/* =========================
   TRES EN RAYA
========================= */

.board{
    display:grid;
    grid-template-columns:repeat(3,120px);
    gap:10px;
    justify-content:center;
    margin-top:30px;
}

.square{
    width:120px;
    height:120px;
    background:#fff;
    color:#000;
    font-size:60px;
    display:flex;
    justify-content:center;
    align-items:center;
    border-radius:10px;
    cursor:pointer;
    font-weight:bold;
}

</style>
</head>

<body>

<button class="btn btn-dark toggleMode" onclick="toggleMode()">
🌙 Modo
</button>

<!-- =========================
     MENU
========================= -->

<section id="mainMenu">

<div class="sun-container">

    <div class="ray r1" onclick="openModule('sopa')">
        🐾 SOPA
    </div>

    <div class="ray r2" onclick="openModule('quiz')">
        🧠 QUIZ
    </div>

    <div class="ray r3" onclick="openModule('snake')">
        🐍 SNAKE
    </div>

    <div class="ray r4" onclick="openModule('boardGameModule')">
        🎲 SERPIENTES
    </div>

    <div class="ray r5" onclick="openModule('tictactoe')">
        ⭕ TRES EN RAYA
    </div>

    <div class="sun">

        <div class="face">

            <div class="eye left"></div>
            <div class="eye right"></div>
            <div class="smile"></div>

        </div>

    </div>

</div>

</section>

<!-- =========================
     SOPA
========================= -->

<section id="sopa" class="module">

<div class="container">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel text-center">

<h1>🐾 Sopa de Letras</h1>

<p>
Busca:
GATO - PERRO - LEON - TIGRE
</p>

<div class="grid" id="wordGrid"></div>

<button class="btn btn-primary mt-4" onclick="restartSoup()">
🔄 Reiniciar Sopa
</button>

</div>

</div>

</section>

<!-- =========================
     QUIZ
========================= -->

<section id="quiz" class="module">

<div class="container">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel">

<h1 class="text-center">
🧠 Quiz
</h1>

<div id="quizBox"></div>

</div>

</div>

</section>

<!-- =========================
     SNAKE
========================= -->

<section id="snake" class="module">

<div class="container text-center">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel">

<h1>🐍 Snake</h1>

<p>Usa las flechas del teclado</p>

<canvas id="game" width="500" height="500"></canvas>

</div>

</div>

</section>

<!-- =========================
     SERPIENTES Y ESCALERAS
========================= -->

<section id="boardGameModule" class="module">

<div class="container text-center">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel">

<h1>🐍 Serpientes y Escaleras</h1>

<p>
Múltiplos de 5 = Escaleras 🪜 <br>
Múltiplos de 7 = Serpientes 🐍
</p>

<div id="boardGame"
style="
display:grid;
grid-template-columns:repeat(10,60px);
gap:5px;
justify-content:center;
margin-top:30px;
"></div>

<button class="btn btn-success mt-4" onclick="rollDice()">
🎲 Lanzar dado
</button>

<h3 class="mt-3" id="playerPos">
Posición: 1
</h3>

</div>

</div>

</section>

<!-- =========================
     TRES EN RAYA
========================= -->

<section id="tictactoe" class="module">

<div class="container text-center">

<button class="btn btn-warning backBtn" onclick="goHome()">
⬅ Volver
</button>

<div class="panel">

<h1>⭕ Tres en Raya</h1>

<div id="board" class="board"></div>

<button class="btn btn-primary mt-4" onclick="resetBoard()">
Reiniciar
</button>

</div>

</div>

</section>

<script>

/* =========================
   MODO OSCURO
========================= */

function toggleMode(){
    document.body.classList.toggle("dark");
}

/* =========================
   SPA
========================= */

function openModule(id){

    document.getElementById("mainMenu").style.display="none";

    document.querySelectorAll(".module").forEach(m=>{
        m.classList.remove("activeModule");
    });

    document.getElementById(id).classList.add("activeModule");

    if(id==="snake"){
        startGame();
    }

    if(id==="quiz"){
        current=0;
        score=0;
        loadQuiz();
    }

    if(id==="tictactoe"){
        resetBoard();
    }
}

function goHome(){

    document.querySelectorAll(".module").forEach(m=>{
        m.classList.remove("activeModule");
    });

    document.getElementById("mainMenu").style.display="flex";
}

/* =========================
   SOPA DE LETRAS
========================= */

const size=10;

const words=[
"GATO",
"PERRO",
"LEON",
"TIGRE"
];

const alphabet="ABCDEFGHIJKLMNOPQRSTUVWXYZ";

let soupBoard=[];

for(let i=0;i<size;i++){

    soupBoard[i]=[];

    for(let j=0;j<size;j++){

        soupBoard[i][j]="";
    }
}

function placeWord(word,row,col,direction){

    for(let i=0;i<word.length;i++){

        if(direction==="horizontal"){
            soupBoard[row][col+i]=word[i];
        }

        if(direction==="vertical"){
            soupBoard[row+i][col]=word[i];
        }
    }
}

placeWord("GATO",1,2,"horizontal");
placeWord("PERRO",4,1,"horizontal");
placeWord("LEON",0,7,"vertical");
placeWord("TIGRE",6,3,"horizontal");

for(let i=0;i<size;i++){

    for(let j=0;j<size;j++){

        if(soupBoard[i][j]===""){

            soupBoard[i][j]=alphabet[
                Math.floor(Math.random()*alphabet.length)
            ];
        }
    }
}

const grid=document.getElementById("wordGrid");

let selectedWord="";
let foundWords=[];

soupBoard.forEach(row=>{

    row.forEach(letter=>{

        const div=document.createElement("div");

        div.classList.add("cell");

        div.textContent=letter;

        div.onclick=()=>{

            div.classList.toggle("selected");

            selectedWord+=letter;

            if(words.includes(selectedWord) && !foundWords.includes(selectedWord)){

                foundWords.push(selectedWord);

                Swal.fire({
                    title:"Encontraste "+selectedWord,
                    icon:"success"
                });

                document.querySelectorAll(".selected").forEach(c=>{

                    c.classList.add("found");
                    c.classList.remove("selected");

                });

                if(foundWords.length===words.length){

                    Swal.fire({
                        title:"🎉 Completaste la sopa",
                        text:"Encontraste todas las palabras",
                        icon:"success"
                    });
                }

                selectedWord="";
            }

            if(selectedWord.length>10){
                selectedWord="";
            }
        };

        grid.appendChild(div);

    });

});

function restartSoup(){

    location.reload();
}

/* =========================
   QUIZ
========================= */

const questions=[

{
q:"¿Capital de Francia?",
o:["Madrid","París","Roma","Lisboa"],
a:"París"
},

{
q:"¿Planeta rojo?",
o:["Marte","Venus","Júpiter","Saturno"],
a:"Marte"
},

{
q:"¿Quién pintó la Mona Lisa?",
o:["Da Vinci","Picasso","Van Gogh","Dalí"],
a:"Da Vinci"
}

];

let current=0;
let score=0;

function loadQuiz(){

    if(current>=questions.length){

        Swal.fire({
            title:"Quiz terminado",
            text:"Puntaje "+score+"/"+questions.length,
            icon:"success"
        });

        return;
    }

    const q=questions[current];

    let html=`<h3>${q.q}</h3><div class="row mt-4">`;

    q.o.forEach(op=>{

        html+=`
        <div class="col-md-6 mb-3">
            <div class="card option p-3 text-center"
            onclick="answer('${op}')">
                ${op}
            </div>
        </div>
        `;
    });

    html+="</div>";

    document.getElementById("quizBox").innerHTML=html;
}

function answer(op){

    if(op===questions[current].a){

        score++;

        Swal.fire({
            title:"Correcto",
            icon:"success"
        });

    }else{

        Swal.fire({
            title:"Incorrecto",
            icon:"error"
        });
    }

    current++;

    loadQuiz();
}

/* =========================
   SNAKE
========================= */

const canvas=document.getElementById("game");
const ctx=canvas.getContext("2d");

let snake;
let food;
let dx;
let dy;
let gameLoop;

function startGame(){

    snake=[{x:10,y:10}];

    food={
        x:5,
        y:5
    };

    dx=1;
    dy=0;

    clearInterval(gameLoop);

    gameLoop=setInterval(drawGame,120);
}

document.addEventListener("keydown",e=>{

    if(e.key==="ArrowUp" && dy!==1){
        dx=0;
        dy=-1;
    }

    if(e.key==="ArrowDown" && dy!==-1){
        dx=0;
        dy=1;
    }

    if(e.key==="ArrowLeft" && dx!==1){
        dx=-1;
        dy=0;
    }

    if(e.key==="ArrowRight" && dx!==-1){
        dx=1;
        dy=0;
    }

});

function drawGame(){

    ctx.fillStyle="#111";
    ctx.fillRect(0,0,500,500);

    snake.unshift({
        x:snake[0].x+dx,
        y:snake[0].y+dy
    });

    if(
        snake[0].x===food.x &&
        snake[0].y===food.y
    ){

        food={
            x:Math.floor(Math.random()*20),
            y:Math.floor(Math.random()*20)
        };

    }else{
        snake.pop();
    }

    ctx.fillStyle="red";
    ctx.fillRect(food.x*25,food.y*25,25,25);

    ctx.fillStyle="lime";

    snake.forEach(s=>{

        ctx.fillRect(s.x*25,s.y*25,25,25);

    });

    if(
        snake[0].x<0 ||
        snake[0].y<0 ||
        snake[0].x>=20 ||
        snake[0].y>=20
    ){

        clearInterval(gameLoop);

        Swal.fire({
            title:"Game Over",
            icon:"error"
        });
    }
}

/* =========================
   SERPIENTES Y ESCALERAS
========================= */

const boardGame=document.getElementById("boardGame");

let playerPosition=1;

const snakes=[14,28,49,63,77,98];
const ladders=[5,10,20,25,40,50,80];

for(let i=1;i<=100;i++){

    const cell=document.createElement("div");

    cell.id="cell"+i;

    cell.style.width="60px";
    cell.style.height="60px";
    cell.style.background="#fff";
    cell.style.color="#000";
    cell.style.display="flex";
    cell.style.justifyContent="center";
    cell.style.alignItems="center";
    cell.style.fontWeight="bold";
    cell.style.borderRadius="10px";

    if(ladders.includes(i)){
        cell.style.background="#4caf50";
        cell.innerHTML=i+" 🪜";
    }
    else if(snakes.includes(i)){
        cell.style.background="#f44336";
        cell.innerHTML=i+" 🐍";
    }
    else{
        cell.innerHTML=i;
    }

    boardGame.appendChild(cell);
}

updatePlayer();

function rollDice(){

    let dice=Math.floor(Math.random()*6)+1;

    playerPosition+=dice;

    if(playerPosition>100){
        playerPosition=100;
    }

    if(ladders.includes(playerPosition)){

        playerPosition+=10;

        Swal.fire({
            title:"🪜 Escalera",
            text:"Subiste 10 posiciones",
            icon:"success"
        });
    }

    if(snakes.includes(playerPosition)){

        playerPosition-=10;

        Swal.fire({
            title:"🐍 Serpiente",
            text:"Bajaste 10 posiciones",
            icon:"error"
        });
    }

    updatePlayer();

    if(playerPosition>=100){

        Swal.fire({
            title:"🏆 Ganaste",
            icon:"success"
        });

        playerPosition=1;

        updatePlayer();
    }
}

function updatePlayer(){

    document.querySelectorAll("#boardGame div").forEach(c=>{
        c.style.border="none";
    });

    const current=document.getElementById(
        "cell"+playerPosition
    );

    if(current){
        current.style.border="5px solid blue";
    }

    document.getElementById("playerPos").innerHTML=
    "Posición: "+playerPosition;
}

/* =========================
   TRES EN RAYA
========================= */

let tttBoard=[
    "","","",
    "","","",
    "","",""
];

let player="X";

function resetBoard(){

    tttBoard=[
        "","","",
        "","","",
        "","",""
    ];

    player="X";

    renderBoard();
}

function renderBoard(){

    const game=document.getElementById("board");

    game.innerHTML="";

    tttBoard.forEach((cell,index)=>{

        const div=document.createElement("div");

        div.classList.add("square");

        div.textContent=cell;

        div.onclick=()=>play(index);

        game.appendChild(div);

    });
}

function play(index){

    if(tttBoard[index]!=="") return;

    tttBoard[index]=player;

    renderBoard();

    checkWinner();

    player=player==="X" ? "O" : "X";
}

function checkWinner(){

    const wins=[

        [0,1,2],
        [3,4,5],
        [6,7,8],

        [0,3,6],
        [1,4,7],
        [2,5,8],

        [0,4,8],
        [2,4,6]

    ];

    wins.forEach(w=>{

        const[a,b,c]=w;

        if(
            tttBoard[a] &&
            tttBoard[a]===tttBoard[b] &&
            tttBoard[a]===tttBoard[c]
        ){

            Swal.fire({
                title:"Ganó "+tttBoard[a],
                icon:"success"
            });

            resetBoard();
        }

    });
}

</script>

</body>
</html>
