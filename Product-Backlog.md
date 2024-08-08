# Product Backlog
### COMO delegado QUIERO llenar un formulario con mis datos y presionar un botón PARA acceder a la vista principal 
Criterios de aceptación:
- Si los datos no son válidos, se deberá indicar el error "Usuario y/o contraseña inválidos. Intente nuevamente"
- La contraseña no se debería mostrar
- El nombre de usuario no podrá ser menor a 4 caracteres

### COMO Administradir QUIERO llenar un formulario con mis datos y presionar un botón PARA acceder a la vista principal 
Criterios de aceptación:
- Si los datos no son válidos, se deberá indicar el error "Usuario y/o contraseña inválidos. Intente nuevamente"
- La contraseña no se debería mostrar
- El nombre de usuario no podrá ser menor a 4 caracteres

### COMO Administrador QUIERO agregar un nuevo quipo PARA que esté disponible al momento de generar un cruce
Criterios de aceptación:
- Se debe poder ingresar los datos del equipo: nombre y escudo que lo identifica.
- Si el equipo ya existe, se debe notificar con un mensaje de error "El equipo ya existe" (dato a validar: nombre).
- El nombre del equipo no debe contener caracteres inválidos (Ej: #,$,@,?,etc), se debe notificar con un mensaje de error "Carácter no valido"
- Si los datos son validos el equipo se cargara a la base de datos y se notificara al usuario con un mensaje de validación "Carga exitosa"
- Una vez realizada la carga exitosa se deben habilitar las categorías correspondientes.

### COMO Administrador QUIERO que se generen las categorías necesarias PARA que se habilite en cada equipo
Criterios de aceptación: 
- Se identificara cada categoría por años, incluyendo la palabra "categoría" (ejemplo: categoría 2002)
- Las categorías creadas deben abarcar 20 años en total siendo la "categoría más actual" una que difiera 5 años del año corriente.
- Se deben habilitar en total 5 categorías las cuales precedan a la "categoría más actual" (Ejemplo: Año actual=2024, categorías habilitadas=2019-2018-2017-2016-2015)
- Cada categoría debe estar disponible para cada equipo dentro de la base de datos.

### COMO Administrador QUIERO agregar un jugador a una categoría de un equipo PARA tener un seguimiento de sus posibles sanciones
Criterios de aceptación:
- Se debe poder ingresar los datos del jugador: nombre y apellido.
- Si el jugador ya existe, se debe notificar con un mensaje de error "El jugador ya existe" (dato a validar: nombre y apellido).
- El nombre del jugador no debe contener caracteres inválidos (Ej: #,$,@,?,etc), se debe notificar con un mensaje de error "Carácter no valido".
- Si los datos son validos el jugador se cargara a la base de datos y se notificara al usuario con un mensaje de validación "Carga exitosa".
- Una vez realizada la carga se debe asignar al jugador el estado "habilitado".

### COMO Administrador QUIERO visualizar un listado de equipos existentes PARA poder generar cruces o editar alguno de sus datos
Criterios de aceptación:
- Se recuperan los equipos existentes en la base de datos. En caso de no poder realizar la búsqueda en la base de datos o no existan equipos, se devuelve un mensaje de "No se encontraron equipos".
- Se enlistan los equipos recuperados en una vista ordenados alfabéticamente ascendente uno debajo del otro.
- Se accederá a esta funcionalidad cuando se quiera editar los datos de un equipo como también si se desea crear un cruce.


### COMO Administrador QUIERO cargar un cruce entre dos clubes PARA que los usuarios vean los próximos partidos 

 

### COMO delegado QUIERO ver los partidos en la sección principal para saber contra quien juego en las próximas fechas y ver el estado de validaciones:
Criterios de aceptación:
- COMO delegado QUIERO subir una foto nítida PARA que valide que los jugadores estén habilitados para jugar el partido. 
- COMO Administrador QUIERO visualizar un listado de cruces entre diferentes equipos PARA visualizar de forma rápida todos los encuentros. 
- COMO administrador QUIERO cargar fotos de los jugadores de cada categoría de cada club PARA poder realizar las validaciones de rostro 
- COMO Administrador QUIERO visualizar las categorías de un equipo PARA encontrar más rápido los jugadores de cada encuentro. 

- COMO Administrador QUIERO visualizar los jugadores no reconocidos de una foto PARA validar si están o no habilitados para jugar 

- COMO Administrador QUIERO tocar un checkbox PARA habilitar o inhabilitar a un jugador sancionado 
- COMO Administrador QUIERO visualizar el listado de los jugadores de una categoría PARA tener un acceso rápido al perfil de cada jugador 
- COMO Administrador QUIERO tocar el escudo de uno de los clubes en un partido determinado PARA ver el estado de la validación de dicho club 
- COMO Administrador QUIERO visualizar el listado de jugadores que aparecen en la foto subida PARA validar que todos los jugadores estén habilitados 