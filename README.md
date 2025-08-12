# Examen-base-de-datos
librerias
instalar librerias

sudo npm i fs

sudo npm i csv

sudo npm i pg 

sudo npm i cors

sudo npm i express

sudo npm i mysql2


Conceptos msql
https://gist.github.com/andrescortesdev/9d61c61fede8daaa57a4c6dc10a40cd4

Acceso bases de datos 
https://gist.github.com/andrescortesdev/ffd507f7945e5a7a0c51673e82c9deca

Fetch Async/Await
(https://gist.github.com/andrescortesdev/f689ff14cc7ef867ea24650ebf3d94c7)

Identificacion de las herramientas a trabajar de acuerdo al requerimiento.
https://gist.github.com/andrescortesdev/c24dac4d6af2628074e6186157d5c8c0

// Ejemplo para obtener el ranking de profesiones
app.get('/profesiones', async (req, res) => {
  try {
    const consulta = `
      SELECT profesion, COUNT(*) AS numero_usuarios
      FROM users
      GROUP BY profesion
      ORDER BY numero_usuarios DESC;
    `;
    const resultado = await pool.query(consulta);
    res.json(resultado.rows);
  } catch (error) {
    res.status(500).json({ error: 'Error al obtener el ranking de profesiones.' });
  }
});


-- Contar todos los usuarios
select count(*) from users;

-- Ordenar usuarios por ID de forma descendente
SELECT * FROM users u ORDER BY id DESC;

-- Ordenar usuarios por apellido de forma ascendente
SELECT * FROM users ORDER BY last_name asc;

-- Seleccionar email, nombre y apellido
select email, name, last_name from users;  

-- Mostrar usuarios con edad mayor o igual a 30
SELECT * FROM users WHERE edad >= 30;

-- Mujeres en Colombia con edad entre 25 y 40 años
SELECT * from users WHERE gender = 'femenino' and edad > 25 and edad < 40 and pais = 'Colombia';

-- Usuarios con ingresos superiores a 5 millones de pesos
SELECT * from users where ingresos > '5000000';

-- Usuarios con profesión 'Diseñador' o 'Ingeniero'
select * from users where profesion='diseño' or profesion='Ingeniería de sistemas';

-- Usuarios casados y con al menos 2 hijos
SELECT * FROM users where estado_civil = 1 and hijos >= 2;

-- Usuarios con ingresos menores a sus egresos
select * from users where ingresos < egresos;

-- 10 usuarios con mayor edad
select * from users order by edad DESC limit 10;

-- 5 usuarios más jóvenes que viven fuera de Colombia
select * from users where pais != 'Colombia' order by edad asc limit 5;

-- Usuarios con email que termina en '@hotmail.com'
select * from users where email like '%@hotmail.com';

-- Usuarios con más de 3 hobbies
select * from users where JSON_LENGTH(hobbies)>3;

-- Usuarios sin teléfono fijo ni celular
select * from users where phone like '% %' and cellphone like '% %';

-- Usuarios con 'arte' o 'cine' en sus hobbies
SELECT * from users where JSON_CONTAINS(hobbies,'"arte"') or JSON_CONTAINS(hobbies, '"cine"');

-- Usuarios entre 18 y 25 años y que son solteros
select * from users where edad >= 18 and edad <= 25 and estado_civil= 0; 

-- Usuarios con dirección vacía o nula
SELECT * FROM users WHERE address IS NULL OR address = '';

-- Usuarios cuyo nombre comience por 'J'
select * from users where name LIKE 'J%';

-- Usuarios en países cuyo nombre comience por 'C'
select * from users where pais LIKE 'c%';

-- Usuarios cuyo número de hijos sea par
select * from users where(hijos%2) = 0 and hijos > 0;

-- Usuarios con exactamente dos hobbies
SELECT * FROM users WHERE JSON_LENGTH(hobbies) = 2;

-- Contar usuarios con edad menor a 18 y casados
SELECT COUNT(*) FROM users WHERE edad < 18 AND estado_civil = 1;


-- Cantidad de usuarios por cada país
SELECT pais, count(pais) from users group by pais;

-- Promedio de edad de todos los usuarios
select avg(edad) from users;

-- Ingreso promedio por país
select pais, avg(ingresos) from users group by pais;

-- Cantidad de usuarios con hijos y sin hijos
select 
    sum(case when hijos = 0 then 1 else 0 end) as sin_hijos,
    sum(case when hijos >= 1 then 1 else 0 end) as con_hijos 
from users;

-- Cantidad de usuarios por género
SELECT gender, count(gender) from users group by gender;

-- Ranking de las profesiones más comunes
SELECT profesion, COUNT(*) AS numero_usuarios
FROM users
GROUP BY profesion
ORDER BY numero_usuarios DESC;

-- Usuarios con entre 0 y 2 hijos, agrupados
SELECT hijos, COUNT(*) AS total_usuarios
FROM users
WHERE hijos BETWEEN 0 AND 2
GROUP BY hijos;
