* MYSQL es una base de datos muy famosa.

* Cada fila en una tabla se llama "registro".

* **Producte**
id int identity ---->autonumeric
id int Primary key identity
create table, insert, delete, alter

* La gente suele escribir las palabras reservadas en mayúscula

* MariaDB (OTRA BASE DE DATOS)

* New Query encima de Tabla
```sql
CREATE TABLE producte(
id int PRIMARY KEY IDENTITY(1,1),
nom nvarchar(50) NOT NULL, -- string, máximo 50 chrs
descripcio nvarchar(250) NOT NULL,
preu float,
stock int
);
```

* Nunca se hace pruebas sobre el servidor de producción

* Una vez acabado, clica sobre Ejecutar.

* Crea una Nueva Query y escribe
```sql
insert into Producte
values('Nom2', 'Descripció del producte 2', 100, 4);
insert into Producte
values('Nom3', 'Descripció del producte 3', 153, 1);
insert into Producte
values('Nom4', 'Descripció del producte 4', 10, 23);
-- select * form producte;
```
* Modificamos y ejecutamos:
```sql
--insert into Producte
--values('Nom2', 'Descripció del producte 2', 100, 4);
--insert into Producte
--values('Nom3', 'Descripció del producte 3', 153, 1);
--insert into Producte
--values('Nom4', 'Descripció del producte 4', 10, 23);

select id, nom, descripcio, preu, stock from producte;
select * from producte;
```
* select te permite leer la base de datos

* Refresh por si no aparecen las cosas que estás modificando

* La visualización no tiene nada que ver con la modificación, puedes añar varias veces la misma columna, incluso modificarla (aunque si lo modificas a pelo, no sabrá qué nombre ponerle):
```sql
select id, nom, preu*1.21, stock from producte;
select * from producte;
```
* El comando as te permite crear columnas a partir de otras filas
```sql
select id, nom, preu, preu*1.21 as preuIVA, stock from producte;
select * from producte;
```
* Los datos deben estar lo más machacados posible (lo más filtrados posible):
```sql
select id, nom, preu, preu*1.21 as preuIVA, stock
from producte
where preu >60; -- esta línea te filtra los valores de preu inferiores a 60
--select * from producte;
```
* Incluso se pueden poner condiciones coordinadas con el comando AND:
```sql
--insert into Producte
--values('Nom2', 'Descripció del producte 2', 100, 4);
--insert into Producte
--values('Nom3', 'Descripció del producte 3', 53, 1);
--insert into Producte
--values('Nom4', 'Descripció del producte 4', 10, 23);

select id, nom, preu, preu*1.21 as preuIVA, stock
from producte
where (preu <= 60) AND nom='Nom3'; -- esta línea te filtra los valores de preu inferiores a 60
--select * from producte;
```
* El comando delete nos permite borrar instancias de una tabla.
* !!!!Recomendación, cuando quieras borrar alguna(s) instancia(s) de una talba, es mejor hacer un select con las condiciones de las instancias que deseas borrar, y después, borrarlo.
```sql
delete from producte where id=3 ;
```


* select 2+2;

Te da 4.
```sql
select top 3 * from producte;  -- muestra el top xx de los elementos guardados  
```
```sql
select * from producte
where stock => 2;
order by preu  asc/desc;
```

*Si damos a ejecutar lo hace todo, si seleccionas una parte , solo ejecuta esa parte del código

```sql
select cound(id) from producte; -- cuenta elementos por id que hay
select count(*) from producte; -- cuenta las filas enteras que hay
```


en ficheros management studio->>
```sql
insert into Producte
values('Nom2', 'Descripció del producte 2', 100, 4);
insert into Producte
values('Nom3', 'Descripció del producte 3', 153, 1);
insert into Producte
values('Nom4', 'Descripció del producte 4', 10, 23);
-- select * form producte;
```

```sql
CREATE TABLE Producte(
	id int PRIMARY KEY IDENTITY,
	nom nvarchar(50) NOT NULL,
	descripcio nvarchar(50) NOT NULL, -- string, minimo 50 chrs
	preu float,
	stock int
);
```
* Actualizar, modificar datos:
```sql
update producte set preu = 399 where id= 10;
```