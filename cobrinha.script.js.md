let canvas=document.getElementById("snake");
let contet=canvas.getContext("2d");
let box= 32
let snake= [];
snake[0]={
x: 8 * box,
y: 8 * box
}
let: direction="rigth";

fuction criar BG(){
context.FillRect(0,0,16*box,16*bo);
}
criarCobrinha (){
for(i=0; i <snake.length; i++){
context.fillStyle= "green";
context.Rect (snake [i].x, snake[i].y, box, box);
 }
}
document.addEventListener('keydown',update);
function updat (Event){

if(event.keyCode==37 && direction !="right") direction="left";
if(event.keyCode==38 && direction !="down") direction="up;
if(event.keyCode==39 &&  direction !="left") direction="right";
if(event.keyCode==40 && direction !="up") direction="down";
}
function iniciarJogo (){
if(snake[0].x > 15* box && direction == "right") snake[0].=0;
if(snake[0].x < 0 && direction == "left") snake[0].x = 16*box;
if(snake[0].y > 15* box && direction == "down") snake[0].=0;
if(snake[0].y < 0 && direction == "up") snake[0].y = 16*box;
for (Ii=1;i< snake.length; i++){ 
      if(shake[0].x== shake[i].x && shake[0].y==shake[i].y){
       clearInterval(jogo);
        alerta('Game Over: (');
}
}

criar BG;
criar cobrinha();
drawFood ();
}
let  snake x= snake [0], x;
let snake y= snake [0], y;

if (Direction== "rigth") snakex += box;
if (Direction== "left") snakeX -= box;
if (Direction== "up") snake-=box;
if (Direction== "down") snake +=box;
if (snakeX!= food.x II snakeY != food.y){
snake.pop();
}
else{food.x=Math.floor(Math.random ()*15+1)*box;
     food.y= Math.floor(Math.random ()*15+1)*box;
}

let newHead= {
x: snakex,
y: snakey
}
snake.unshift(newHead);
}
let jogo= setInterval(iniciarJogo.100);

