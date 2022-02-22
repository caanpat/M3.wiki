###### Pseudo-codi (Lunes 24 Enero)

práctica en [Code](code.org)


###### Práctica(Martes 25 Enero)

_Java script_ en [Playcode](playcode.io)

### Ejercicios

#### FOR

```javascript
//recorrer del 1 al 10 
for ( var count =0; count <10; count ++);
```
```javascript
//recorrer con el índice de 0 a 10 y añadir si es número par o impar
 for (var count =0; count < 10; count++) {
  if(count%2==0){
    console.log(count+"par");
  }else{
    console.log(count+"impar");
  }
}
```
```javascript
//recorrer, pero ponemos cantidad máxima dentro de una variable
var alumnesMax = 100
for( var j=0;j< alumnesMax;j++) {
  console.log(j);
}
```
```javascript
//contar del 0-100 => dividir % 2 => si es par +1 / si es impar +1 => variable 1 +1 => vuelve a empezar
var numPares=0;
var numImpares=0;

for(var i=0;i<100;i++){
  if (i%2==0){
    numPares= numPares+1;
  }else{
    numImpares = numImpares+1;
  }
} console.log ("hay " + numPares +" números pares")
console.log ("hay "+ numImpares+ " números impares");

// otra forma de declarar los impares

if (i%2!=0)
numImpares = numImpares+1;
```

```javascript
//hacer pirámide/triángulo de'a's

var texto= "a";
var i= 0;

for (;i<20; i++){
  console.log (texto);
  texto=texto+ "a";
}
```

```javascript
//acortar carácteres

var texto= "hola";
console.log(texto);
texto=texto.slice(0,-1);
console.log(texto);
// x 2 etc
```
```javascript

//crear un ARRAY 
var frutas =[];
var frutas= ['a','b','c'];


//iterar un array : 
var frutas = ['a','b','c'];
for (var i= 0; i<3; i++){
    console.log (frutas [i]);
} 
```
```javascript
//Recorrer array 
var frutas=['1','2','3'];
var max= frutas.length
for(var i=0;i< max;i++){
    frutas.pop();
}
console.log(frutas);

```
```javascript
//recorrer y uso break cuando se cumpla la condición
for (var i=0;i<10;i++){
    console.log(i);
    if (i==4){
        break;
    }
}
```
```javascript
// creamos array, recorremos array y si se cumple la condición paramos
var nums=['1','2','3','4','5','6','7','8','9','10'];
var i=0;
while (i<10{
    console.log(i);
    i++;
    if(i==5){break;}
```
```javascript
//creamos array, recorremos array y si se cumple la condición , hacemos lo que dice y paramos
var nums=['1','2','3','4','5','6','7','8','9','10'];
var i=0;
var max=nums.length;
while (i<max){
    console.log(nums[i]);
     if(nums[i]==4){
         console.log('encontrado');
         break;
     } i++
}
```
```javascript
// tenemos una variable y a partir de este creamos dos arrays , uno para pares y otro para impares
var nums = [10,8,50,40,35,1];
var pares=[];
var impares=[];
var max= nums.length;

for(var i=0;i<max; i++){
    if(i%2==0){
        pares.push(nums[i])
    }else{
        impares.push(nums[i])
    }
} console.log(pares);
console.log(impares);
```