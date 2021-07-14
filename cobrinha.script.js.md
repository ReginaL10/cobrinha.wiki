let canvas=document.getElementById("snake");
let contet=canvas.getContext("2d");
let box= 32
let snake= [];
snake[0]={
x: 8 *box,
y: 8* box
}

fuction criar BG(){
context.FillRect(0,0,16*box,16*bo);
}
criarCobrinha (){
for(i=0; i <snake.length; i++){
context.fillStyle= "green";
context.Rect (snake [i].x, snake[i].y, box, box);
}
}
criar BG
criar cobrinha();