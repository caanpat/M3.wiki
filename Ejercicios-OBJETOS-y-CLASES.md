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