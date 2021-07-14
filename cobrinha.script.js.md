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
function iniciarJogo (){
criar BG
criar cobrinha();
}
let  snake x= snake (0), x;
let snake y= snake (0), y;

if (Direction== "rigth") snakex += box;
if (Direction== "left") snakeX -= box;
if (Direction== "up") snake-=box;
if (Direction== "down") snake +=box;
snake.pop();

let newHead= {
x: snakex,
y: snakey
}
snake.unshift(newHead);
}
let jogo= setInterval(iniciarJogo.100);

