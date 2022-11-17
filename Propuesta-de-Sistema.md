
# Introducción
Documentación conformada por varios de los puntos que son parte de `VetSys` en la totalidad de su sistema.

# Resumen Ejecutivo

- ## `El cuándo` 

Un `2/5/22` se nos encomendó conformar para la materia de `Modelos y sistemas` en la `Escuela de educación secundaria técnica Nº4 de Berazategui` un equipo de trabajo con el objetivo de desarrollar un sistema a elección como proyecto general para todo el transcurso del año.

- ## `El quienes`

El equipo rápidamente se organizo y dividió en los siguientes roles:

  > - `Pezet Diego` **Diseño y Programación.**
  > - `Santacruz Lucas` **Infraestructura (Hosting, Herramientas, etc) y Documentación.**
  > - `de la Cerda Brisa` **Infraestructura (Hosting, Herramientas, etc) y Diseño.**
  > - `Correia Marcos` **Programación y Testeo.**

Cada miembro del equipo se acoplo a la tarea que mejor podía realizar priorizando la eficiencia a la hora de trabajar.

- ## `El qué y por qué`

Teniendo Conformado el equipo la incógnita era clara `¿Que Sistema íbamos a crear?` 
La respuesta a la pregunta fue dada por nuestro programador principal, el cual propuso crear un sistema enfocado a una veterinaria, el motivo de esta propuesta se debía a que un familiar cercano practicaba esta profesión y en una charla casual con ella surgió el pedido y la oportunidad.

La idea fue rápidamente aceptada por todo el grupo y con ello la planificación comenzó.
Teniendo cubierto el concepto sobre el cual trabajar, teníamos que pensar `¿Qué debía solucionar el sistema?`
La charla con la familiar nos devolvió el 'feedback' necesario para trabajar:

 > - `Optimizar los registros en papel pasándolos al formato digital.`
 > - `Generar una interacción directa entre cliente y veterinaria.`
 > - `Facilitar la tarea de manejar turnos y fichas de pacientes.`
 > - `Hacer un seguimiento mas ágil de pacientes y registros.`


De esta manera nació la idea y conceptualización inicial de  **VetSys** como sistema de administración veterinario.

 
- ## `El cómo` 

Debido a que todos los integrantes ya poseían experiencia previa desarrollando sistemas informáticos `(Especialmente Soluciones Web y Similares)` el como íbamos a realizar
el sistema estaba bastante claro. 

Se opto por utilizar un enfoque clásico de administración informático y persistencia de bases de datos, mejor conocido como `CRUD (Create, Read, Update and Delete)`.
El sistema seria desarrollado en base a lenguajes de programación Web y de manejo de base de datos.
Del mismo modo todo el trabajo realizado seria registrado, guardado y auditado mediante `GitHub` en un repositorio.
En cuanto de detalles y funcionalidades futuras o correcciones a implementar contábamos con la asistencia de tanto profesor como cliente.





# Recomendaciones de los analistas
El equipo de analistas de sistemas recomienda para el correcto funcionamiento y utilización del sistema poseer al menos una computadora o laptop estándar y contar con una 
conexión a internet estable.

Entre otros requisitos respecto al software es necesario poseer los siguientes programas y herramientas instaladas en la computadora.

 - En caso de desear hostear el sistema de manera local [XAMPP](https://www.apachefriends.org/es/index.html) 
 - Instalar un Navegador, de preferencia `Google Chrome/ Mozilla Firefox.`
 - `Visual Studio Code` o cualquier IDE de preferencia en caso de querer manipular las funcionalidades del sistema. 

# Diagramación y Esquemas de estudio

A lo largo del desarrollo del proyecto nos encontramos en necesidad de esquematizar el sistema para un mayor entendimiento y mejor planificación del mismo. La metodología usada durante el desarrollo fue la Ágil.

![modelo](https://user-images.githubusercontent.com/56304084/201986261-9ad39b2c-74ef-4219-a122-23fe9f0815cb.png)


- `Diagrama de casos de uso `

![DiagCasosdesuso](https://user-images.githubusercontent.com/56304084/201427800-6015122d-388f-44aa-8b57-89b0293409d1.png)

- `Diagrama de clases `

![DiagClases](https://user-images.githubusercontent.com/56304084/201427803-d923c665-a231-4477-b839-f30d50395c02.png)

- `Diagrama de Entradas y salidas`

![DiagEntSal](https://user-images.githubusercontent.com/56304084/201427807-205e64f6-def5-4f25-af21-5a3e1ebb01a1.png)

- `Diagrama de Entidad-Relación`

![DiagER](https://user-images.githubusercontent.com/56304084/201427808-378a5d1b-e3e4-4469-ad0c-9b4118627a08.png)


## Tecnologías 

Hemos implementado el uso de muchas herramientas para completar el sistema de información descrito. Se ha desarrollado a la completitud el sistema con las siguientes tecnologías:

* ![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white) 
* ![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white) 
* ![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)
*  ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)
* ![Bootstrap](https://img.shields.io/badge/bootstrap-%23563D7C.svg?style=for-the-badge&logo=bootstrap&logoColor=white) (FrameWork)
*  ![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=for-the-badge&logo=mariadb&logoColor=white)
* <a href='https://github.com/shivamkapasia0' target="_blank"><img alt='PHP' src='https://img.shields.io/badge/MyADMIN-100000?style=for-the-badge&logo=PHP&logoColor=83597B&labelColor=000000&color=83597B'/></a> (Gestor de base de datos)
* ![MySQL](https://img.shields.io/badge/mysql-%2300f.svg?style=for-the-badge&logo=mysql&logoColor=white) 



# Alternativas

Debido a que el sistema  esta enfocado en un funcionamiento de Crear/Leer/Editar/Borrar Registros el mismo puede ser adaptado en múltiples contextos dependiendo de las necesidades del usuario. La persistencia CRUD en cuanto concierne en la administración de bases de datos es el cimiento básico para estos tipos de sistemas.

Por lo tanto, se proponen 3 posibles alternativas:

- `La Veterinaria: Sistema Actualmente propuesto, Se crean, leen, editan y borran registros tanto de pacientes como de clientes así como también se administran los turnos de los mismos.`

- ` El Banco: Debido a la naturaleza del CRUD, en un banco donde constantemente se manejan y alteran los datos de clientes inversiones y capital entre muchas cosas mas, seria de mucha utilidad la implementación del sistema.`

- `La Escuela: El ejemplo mas primitivo de aplicación del CRUD es la escuela. Constantemente se administran los datos de alumnos, docentes y empleados, el sistema encajaría como anillo al dedo.`


En los 3 casos costos y beneficios no cambiarían en nada con los ya propuestos, la naturaleza versátil del sistema y su adaptabilidad es una de sus principales virtudes, por lo que las desventajas verdaderamente no existen en este caso.


# Conclusión de la propuesta

Para concluir con esta parte de la documentación, teniendo en cuenta todo lo anteriormente planteado, se nos deja en claro que en su totalidad el sistema fue desarrollado correctamente.
y del mismo modo pudo ser implementado en su entorno correspondiente si mayores complicaciones.

Por tanto se concluye que `VetSys` es:

- [x] Confiable y seguro con los datos.
- [x] Ágil y optimo para el manejo de registros
- [x] Completo y Intuitivo con los usuarios comunes.
- [x] Útil y Practico para la veterinaria.
- [x] Funcional en varios ecosistemas.
