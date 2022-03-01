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