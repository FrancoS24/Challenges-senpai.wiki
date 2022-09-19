/* Escribir un programa que muestre un prompt donde el usuario ingresa un numero, luego muestra otro prompt pidiendo, 
otro numero, finalmente el programa muestra una alerta con el resultado de la suma */

let num1 = parseInt(prompt("Ingrese un numero"));
let num2 = parseInt(prompt("Ingrese otro numero"));
let total = num1 + num2;

alert('El resultado de la suma es: ' + total)

/* Crear un programa donde el usuario ingrese un prompt la temperatura en celcius y el programa muestre en una alerta la temperatura en Fahrenheit */

let celcius = parseInt(prompt("Ingrese la temperatura en Celcius"));
let fahrenheit = ((celcius * 9/5) + 32);

alert("La cantidad de " + celcius + " grados Celcius son " + fahrenheit + " grados Fahrenheit");


/* Pedir un numero a un usuario a traves de un prompt y luego dividirlo por 10 */

let numero = parseInt(prompt("Ingrese un numero"));
alert(numero / 10);

/* Si a= [1,2,3] crear un script que diga si tipo de dato */
let dato = typeof(a=[1,2,3])
console.log(dato)

