##### CREACIÓN OBJETOS
```javascript
var C1={
    //clave (keys): valor (value)
    marca:'audi',
    modelo: 'A4',
    km: 50.000,
    cv: 150,
    descripcion: function(){
        return this.marca +" "+ this.modelo;
    },

};

console.log (C1.descripcion());
C1.km=10.000// podemos cambiar el valor de la clave

```
```javascript
// recorrer l'objecte 
 for ( var x in xxx){
 console.log (i+ " "+ xxx[i]);
 }
 
var coche={
   
    marca:'audi',
    modelo: 'A4',
    km: 50.000,
    cv: 150,
    velocidad: 70,
    anños: 10,
    precio:9000,
    descripcion: function(){
        return this.marca +" "+ this.modelo;
    },
    acelerar: function(){
        this.velocidad+=10;
    }

};

for (var i in coche){
    console.log (i + " : "+ coche[i]); // primer indice recorre keys y [i] recorre values
    }
    
    
//se puede acceder a un método y modificarlo desde fuera
coche.cv=170

    
//Palabras reservadas

const keys= Object.keys(coche);
console.log(keys);
console.log (Object.keys(coche));
console.log (Object.values(coche));
```

##### OBJETO PRODUCTO

```javascript
//Enunciado: 
//PRODUCTO
//   precio:100,
//   precioIVA:121,
//   precioDescuento:90,
//   precioDescuentoIVA: 99,
    
//   1 set precio
//     producto.precio=100  /insertando x numero, debe calcular los diferentes precios
    
//  4 get para obtener distintos precios
    
var producto={
    precio:0,
    precioIVA: 0,
    precioDescuento: 0,
    precioDescuentoIVA: 0,
    
    get preu(){
        return this.precio;
    },
    
    get precioconIVA (){
        return this.precioIVA;
    },
    
    get precioconDescuento(){
       
        return this.precioDescuento;
    },
    
    get precioconDescIVA(){
       
        return this.precioDescuentoIVA;
          
    },
    
    set preu (precio){
        this.precio= precio;
        this.precioIVA= precio*1.21;
        this.precioDescuento= this.precio - (this.precio*0.10);
        this.precioDescuentoIVA= this.precioconDescuento*1.21;
    },
    
}

producto.preu= 100;
console.log (producto.preu);
console.log (producto.precioconIVA);
console.log (producto.precioconDescuento);
console.log (producto.precioconDescIVA);

```
##### SET Y GET
```javascript

 //fuera del objeto get y set se ven como propiedades normales
 
 //A get no se ponen operaciones, eso en SET . get solo obtiene info

var persona= {
   
    nombre: '',
    apellido:'',
    medidas:{
    altura: 180,
    peso:75,
    },
    
    get nombreCompleto(){ //funciona como una propiedad del objeto
        return this.nombre+ " "+ this.apellido;
    },
    set nombreCompleto(nom){
        var nameSurname=nom.split(" "); //asignamos nombre y apellido y partimos para obtenerlos por separado
         // '||' lo usamos como if. Es un 'or' . Si no hay escrito algo en ese valor, aparece un espacio o lo que pongamos entre ''.
        this.nombre= nameSurname[0] || ''; 
        this.apellido=nameSurname[1] || '';
       
    }
      
}

persona.nombreCompleto="Oscar Garcia";
console.log (persona.nombreCompleto); // se llama sin () como si fuera un valor


//CONSTRUCTOR Nunca lleva return, método que siempre que hacemos un 'new' pasa los valores
//se usa instead de set/get

ej:

constructor (nombre, apellido){
        this.nombre=nombre;
        this.apellido= apellido;
```

#### CREACIÓN CLASES

```javascript
class producto{
    constructor (nombre,precio){
        this.nombre=nombre;
        this.precio=precio;
    }
}

var p1= new producto ('pera',10);
var p2= new producto ('manzana',5);
```

```javascript

class producto{
    
    precio=0;
    precioIVA=0;
    nombre="";
    
    constructor (nombre,precio){
        this.nombre=nombre;
        this.precio=precio;
    }
}

var manzana= new producto ('manzana',10);
var pera= new producto ('pera',5);
var pollo= new producto ('pollo',6);
var piña= new producto ('piña',3);
console.table(pera);

```

```javascript

//crear clase coche y varios objetos. y luego suma total kilometros recorridos(eso fuera de la clase)

class coche{
    
    marca="";
    modelo="";
    precio=0;
    km=0;
    
    constructor (marca,modelo,precio,km){
        this.marca=marca;
        this.modelo=modelo;
        this.precio=precio;
        this.km=km;
    }
}

var C1= new coche ('Seat','Ibiza',2000,20400);
var C2= new coche ('Ford','Mondeo',10000,5000);
var C3= new coche ('Nissan', 'Micra', 1800,30000);

//creamos array para meter todos los objetos
var coches=[];
coches.push(C1,C2,C3);
console.table (coches);

//calcular km forma sencilla
var kmTotal= C1.km +C2.km+C3.km;
console.log(kmTotal);

//calcular km 
var max= coches.length;
var sumaKm= 0;
var precioTotal=0;

for (var i=0; i<max;i++){
    sumaKm += coches[i].km;// sumaKm = sumaKm + coches[i].km;
    precioTotal+=coches[i].precio;
} 

console.log (sumaKm)
console.log(precioTotal);
   

 // PARA ACCEDER DENTRO DEL OBJETO xxx[I].xxx
```  
 ##### CLASE PARKING Y COCHE
```javascript
 
 class Parking{
    constructor(){
        this.coches= [];
        this.kms= 0;
    }
    agregarCoche (coche){
        this.coches.push(coche);
        this.kms += coche.km; // otra forma de obtener los kms cada vez que agregamos un coche
    }
    obtenerKmTotal (){
        var max= this.coches.length;
        var suma= 0;
        for (var i=0; i<max;i++){
             suma += this.coches[i].km;
            
        } 
        return suma;
    }
    obtenerkms(){
        return this.kms;
    }
}

class coche {
    
    marca="";
    modelo="";
    precio=0;
    km=0;
    
    constructor (marca,modelo,precio,km){
        this.marca=marca;
        this.modelo=modelo;
        this.precio=precio;
        this.km=km;
    }
}


var C1= new coche ('Seat','Ibiza',2000,20400);
var C2= new coche ('Ford','Mondeo',10000,5000);
var C3= new coche ('Nissan', 'Micra', 1800,30000);

var p1= new Parking();
p1.agregarCoche(C1);
p1.agregarCoche(C2);
p1.agregarCoche(C3);

console.log(p1.obtenerKmTotal());
console.log(p1.obtenerkms());

```



##### CLASES CARRITO Y PRODUCTO

```javascript
//EJERCICIO PARA MARTES 29
//per eliminar productes podem utilitzar funcions, amb 'identificació' o 'tipus'

//eliminarProductos(tipo)
//eliminarProductosId (id)

class carrito{
    constructor(){
        this.productos=[];
        this.precios=0;
        this.preciosIVA=0;
    }
    
    agregarProducto(producto){
        this.productos.push(producto);
        this.precios += producto.precio;
        this.preciosIVA += producto.precioIVA;
    }
    
    obtenerPrecios(){
        return this.precios;
    }
    
    obtenerPreciosIVA(){
        return this.preciosIVA;
    }

    obtenerProductos(){
        return this.productos;
    }
    
    eliminarProductosTipo(tipo){
         
        for(var i=0;i<this.productos.length;i++){
            if (this.productos[i].tipo == tipo){
                this.precios -= this.productos[i].precio;
                this.preciosIVA -= this.productos[i].precioIVA;
                this.productos.splice(i,1);
                i--;
            }
        }
        
     }
    eliminarProductoPorId (id){
        
        for(var i=0;i<this.productos.length;i++){
            if (this.productos[i].id == id){
                this.precios -= this.productos[i].precio;
                this.preciosIVA -= this.productos[i].precioIVA;
                this.productos.splice(i,1); 
                break;
            }
        }
        
    } 
    
}

class producto{
    
    constructor(id,nombre,precio,tipo){
        this.id= id;
        this.nombre=nombre;
        this.precio=precio;
        this.tipo=tipo;
        this.precioIVA= precio*1.21;
    }
        
    obtenerPrecio(){
        return this.precio;
    }
   
    obtenerPrecioIva(){
       return this.precioIVA;
    }
   
    obtenerPrecioDescuento(){
       return this.precioDescuento;
    }
    obtenerPrecioDescuentoIVA(){
       return this.precioDescuentoIVA;
    }


}
  
var p1= new producto(10001,'manzana 2kg',3,'fruta');
var p2= new producto(20001,'lentejas 1kg',2, 'legumbres');
var p3= new producto(30001,'pollo 2kg',8,'carne');
var p4= new producto(10002,'sandía 1.5kg',4, 'fruta');
var p5= new producto(40001,'merluza 1kg',5, 'pescado');
var p6= new producto(10003,'pera 2kg',3,'fruta');

var carro1= new carrito();
carro1.agregarProducto(p1);
carro1.agregarProducto(p2);
carro1.agregarProducto(p3);
carro1.agregarProducto(p4);
carro1.agregarProducto(p5);
carro1.agregarProducto(p6);

console.log(carro1.obtenerPrecios());
console.log(carro1.obtenerPreciosIVA());

```