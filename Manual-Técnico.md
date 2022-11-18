# Introducción
El actual documento tiene como objetivo proporcionarle al programador, desarrollador, analista o técnico un vistazo sobre como funciona el sistema y de que manera esta conformado en caso de que el mismo necesite cualquier tipo de mantenimiento o actualización. 

# Funciones 

- Las variables de las funciones son extraidas de la base de datos `MedSys.sql` y de los POST dentro del codigo
- A continuacion se repasaran las principales dentro del programa 


### `Borrar turnos anteriores` 
 > - Al cargar la página se borran todos los turnos antiguos, para ahorrar espacio.

```php 
$sql = "DELETE FROM turnos WHERE DATE(start) < CURDATE()";
$stmt = $conn->prepare($sql);
$stmt->execute();
```



## Turnos 

### `Cancelar y aceptar turnos`

 > - Toma el número de turno y modifica el status de este en la base de datos.

```php 
//Cancelar y aceptar turnos//
if (isset($_REQUEST['cancelar'])) {
    $sql = "UPDATE turnos SET status='Cancelado' WHERE id = :id";
    $stmt = $conn->prepare($sql);
    $stmt->bindParam(':id', $id, PDO::PARAM_INT);
    $id = $_REQUEST['id'];
    $stmt->execute();
    echo "<meta http-equiv='refresh' content='0'>";
}
if (isset($_REQUEST['aceptar'])) {
    $sql = "UPDATE turnos SET status='Confirmado' WHERE id = :id";
    $stmt = $conn->prepare($sql);
    $stmt->bindParam(':id', $id, PDO::PARAM_INT);
    $id = $_REQUEST['id'];
    $stmt->execute();
    echo "<meta http-equiv='refresh' content='0'>";
}

```

### `Editar Turnos`
 > - Permite editar los turnos existentes.

```php
    if(isset($_POST['editarturno'])){

        $mascota = $conn->prepare("SELECT nombre FROM mascotas WHERE id_mascota = ".$_POST['id_mascota']."");
        $mascota->execute();
        $nombre = $mascota->fetchColumn();
        
        $update = $conn->prepare("UPDATE `turnos` SET `title`=:title,`asunto`=:especialidad,`id_mascota`=:id_mascotas,`mascota`=:mascota,`start`=:fecha WHERE id=:id ");
        $update->bindparam(':id', $_GET['turno_id']);
        $update->bindparam(':mascota', $nombre);
        $update->bindparam(':especialidad', $_POST['especialidad']);
        $update->bindparam(':fecha', $_POST['fecha']);
        $update->bindparam(':id_mascotas', $_POST['id_mascota']);
        $update->bindValue(':title',$nombre.' | '.$_POST['especialidad']);
        
       // varificacion de la actualización
        if($update->execute()){
            header('refresh');
            $mensaje="Actualizacion exitosa";
        }
    }
```

### `Eliminar Turnos `

 > - Permite eliminar un turno mediante su id.

```php
    if(isset($_POST['eliminarturno'])){
        // Obtener la id del turno seleccionado para eliminarlo
        $id=$_GET['turno_id'];
       //Ejecutando la eliminación de la tabla turnos
        $drop = $conn->prepare("DELETE FROM turnos where id='$id' ");
        
        
       // Verificacion de la eliminación
        if($drop->execute()){
            header('Location: medsys.php');
            $mensaje="Eliminación exitosa";
        }
    }
```

### `Display Turnos`

 > - Muestra los turnos de las mascotas del cliente llamándolos desde la base de datos Tabla `Turnos`.

```php
// Display de turnos//
if ($user['status'] == 0) {
    $stmt = $conn->prepare("SELECT FROM turnos WHERE dni_cliente = :dni ORDER BY start");
    $stmt->bindParam(':dni', $user['dni']);
    $stmt->execute();
    $results_turnos = $stmt->fetch(PDO::FETCH_ASSOC);

    $turnos = null;

    if (is_countable($results_turnos)) {
        if (count($results_turnos) != 0) {
            $turnos = $results_turnos;
        }
    }
} else {
    $stmt = $conn->prepare("SELECT * FROM turnos WHERE DATE(start) = CURDATE() AND status = 'Confirmado'");
    $stmt->execute();
    $result_turnos = $stmt->fetchAll();

    $turnos_hoy = null;

    if (is_countable($result_turnos)) {
        if (count($result_turnos) != 0) {
            $turnos_hoy = $result_turnos;
        }
    }

    $stmt = $conn->prepare("SELECT * FROM turnos WHERE DATE(start) >= CURDATE() AND status = 'Pendiente' ORDER BY start");
    $stmt->execute();
    $result_turnos = $stmt->fetchAll();

    $turnos_pendientes = null;

    if (is_countable($result_turnos)) {
        if (count($result_turnos) != 0) {
            $turnos_pendientes = $result_turnos;
        }
    }

    $stmt = $conn->prepare("SELECT * FROM turnos WHERE DATE(start) > CURDATE() AND status = 'Confirmado' ORDER BY start");
    $stmt->execute();
    $result_turnos = $stmt->fetchAll();

    $turnos_confirmados = null;

    if (is_countable($result_turnos)) {
        if (count($result_turnos) != 0) {
            $turnos_confirmados = $result_turnos;
        }
    }
}
```

### `Crear Turnos`
 > - Inserta en la tabla `Turnos` los datos designados.

```php
if (!empty($_POST['id_mascota']) && !empty($_POST['asunto']) && !empty($_POST['fecha'])) {
    $row = $conn->prepare("SELECT nombre FROM mascotas WHERE id_mascota = " . $_POST['id_mascota'] . "");
    $row->execute();
    $nombre = $row->fetchColumn();

    $sql = "INSERT INTO turnos (title,dni_cliente,cliente,asunto,id_mascota,mascota,status,start,domicilio) values 
        (:title,:dni,'" . $user['nombre'] . " " . $user['apellido'] . "',:asunto,:id_mascota,:mascota,'Pendiente',:fecha,:domicilio)";

    $stmt = $conn->prepare($sql);
    $stmt->bindValue(':title', $nombre ." | ". $_POST['asunto']);
    $stmt->bindParam(':dni', $user['dni']);
    $stmt->bindParam(':asunto', $_POST['asunto']);
    $stmt->bindParam(':id_mascota', $_POST['id_mascota']);
    $stmt->bindParam(':mascota', $nombre);
    $stmt->bindParam(':fecha', $_POST['fecha']);
    $stmt->bindParam(':domicilio', $_user['domicilio']);
    if ($stmt->execute()) {
        $message = 'Turno solicitado';
        echo "<meta http-equiv='refresh' content='0'>";
    } else {
        $message = 'Error. Revise los datos';
    }
}
```
## Mascotas 

### `Insertar Mascotas`
 > - Crea un entry de mascota en la tabla `Mascotas`.

```php
//Insertar mascotas
if (!empty($_POST['nombre']) && !empty($_POST['especie']) && !empty($_POST['sexo'])) {

    $sql = "INSERT INTO mascotas (nombre,especie,sexo,dueño,id_dueño) values 
        (:nombre,:especie,:sexo,'" . $user['nombre'] . " " . $user['apellido'] . "'," . $user['dni'] . ")";

    $stmt = $conn->prepare($sql);

    $stmt->bindParam(':nombre', $_POST['nombre']);
    $stmt->bindParam(':especie', $_POST['especie']);
    $stmt->bindParam(':sexo', $_POST['sexo']);

    if ($stmt->execute()) {
        $message = 'Mascota agregada';
    } else {
        $message = 'Error. Revise los datos';
    }
}
```


### `Obtener Datos de Mascotas` 
 > - Obtiene los datos de la tabla `mascotas`.

```php
//Obtener datos de mascotas
$stmt = $conn->prepare("SELECT * FROM mascotas WHERE id_dueño = " . $user['dni'] . "");         /*Estas 3 lineas son la query de la clase*/
$stmt->bindParam(':dni', $user['dni']);
$stmt->execute();
$results_mascotas = $stmt->fetch(PDO::FETCH_ASSOC);

$mascotas = null;

if (is_countable($results_mascotas)) {
    if (count($results_mascotas) != 0) {
        $mascotas = $results_mascotas;
    }
} 
```

### `Mostrar Información de mascotas`

 > - Muestra la información de la mascota seleccionada mediante ID.
```php
//Mostrar información de mascota
if (isset($_GET['datos_mascota'])) {
    $stmt = $conn->prepare("SELECT * FROM mascotas WHERE id_mascota = :id");
    $stmt->bindParam(':id', $_GET['datos_mascota']);
    $stmt->execute();
    $results = $stmt->fetch(PDO::FETCH_ASSOC);

    $mascota = null;

    if (count($results) > 0) {
        $mascota = $results;
    }
```

### `Borrar Mascota`
 > - En base a una ID obtenida por URL borra los datos de la mascota correspondiente.

```php 
if(array_key_exists('deleteBtn', $_POST)) {
    borrarMascota();
}

function borrarMascota() {
    include("database.php");
    $sql = "DELETE FROM mascotas WHERE id_mascota = " . $_GET['datos_mascota'] ."";
    $stmt = $conn->prepare($sql);
    if ($stmt->execute()) {
        header("location: pacientes.php");
        echo "
        <br>
        <div class='container border h5'>
          <p>
            Mascota eliminada
          </p>
        </div>";
    } else {
        echo $sql;
    }
}
```


## Fichas 

### `Crear Fichas`

 > - Inserta en la tabla `fichas` un nuevo registro.

```php
if ($_POST) {php
    $sql = "INSERT INTO fichas VALUES (NULL, $id, :mascota, :fecha, :maniobra, :descripcion, :estudios_complementarios, :diagnostico, :tratamiento, :indicaciones)";
    $stmt = $conn->prepare($sql);
    $stmt->bindParam(':mascota',$title);
    $stmt->bindParam(':fecha',$_POST['fecha']);
    $stmt->bindParam(':maniobra',$_POST['maniobra']);
    $stmt->bindParam(':descripcion',$_POST['descripcion']);
    $stmt->bindParam(':estudios_complementarios',$_POST['estudios_complementarios']);
    $stmt->bindParam(':diagnostico',$_POST['diagnostico']);
    $stmt->bindParam(':tratamiento',$_POST['tratamiento']);
    $stmt->bindParam(':indicaciones',$_POST['indicaciones']);

    if ($stmt->execute()) {
        header('Location: fichas_Display.php?datos_mascota=' . $id . '');
    } else {
        echo $sql;
    }
}
```

### `Display Fichas`

 > - Muestra las fichas de las visitas en pantalla.
```php 
//Display de Fichas
$data = $_GET['datos_mascota'];

$stmt = $conn->prepare("SELECT nombre FROM mascotas WHERE id_mascota = $data");
$stmt->execute();
$results = $stmt->fetch(PDO::FETCH_ASSOC);

$title = $results["nombre"];

$stmt = $conn->prepare("SELECT * FROM fichas WHERE id_mascota = $data");
$stmt->execute();
$results = $stmt->fetchAll();

$ficha = null;

if (count($results) > 0) {
    $ficha = $results;
}
```

# Administración

Paso a paso del como desempeñar las funciones del administrador correctamente.

> `Usuario Admin:12345678`
> `Contraseña Admin:1234`

- ## `Asignar Turnos`

> 1. - `Ingresamos con el usuario Admin y nos posicionamos en el menu principal.`
![1](https://user-images.githubusercontent.com/56304084/202596857-ef1fa9c3-be17-498f-bb5a-556eeba1b450.png)

> 2. - `Nos dirigimos a la pestaña de asignar turnos.`
![2](https://user-images.githubusercontent.com/56304084/202596866-0cf2aa92-d7c1-447b-be97-1fe754b9a4c9.png)

> 3. - `Seleccionamos el cliente/usuario al que se le asignara el turno.`
![3](https://user-images.githubusercontent.com/56304084/202596868-a754a1f2-6bf8-4a22-80f5-a162acb0e241.png)

> 4. - `Rellenamos con los datos correspondientes.`
![4](https://user-images.githubusercontent.com/56304084/202596882-7138565e-cec6-47b0-8499-3a8101393d24.png)

> 5. - `El turno entonces sera confirmado y asignado`
![5](https://user-images.githubusercontent.com/56304084/202596889-3115bc96-09d5-4101-961a-020da75b41a7.png)


- ## `Editar Turnos`

> 1. - `Nos dirigimos a la pestaña de editar turnos`
![1](https://user-images.githubusercontent.com/56304084/202598667-4623bd77-5d5d-4669-8199-b5cf0ab9a927.png)

> 2. - `Seleccionamos el cliente/usuario al que se le editara el turno`
![2](https://user-images.githubusercontent.com/56304084/202598676-5100ba0d-953c-4f74-b72c-a175dbfc6e21.png)

> 3. - `Cambiamos los datos correspondientes.`
![3](https://user-images.githubusercontent.com/56304084/202598687-cc82632e-3600-4e9e-8c02-666a03648ff1.png)

> 4. - `El turno entonces sera actualizado`
![4](https://user-images.githubusercontent.com/56304084/202598702-d08519d1-2113-4b51-8e05-a4859aea6494.png)

- ## `Cargar Datos de Mascota`

 > 1. - `Nos dirigimos a la pestaña de paciente.`
![1](https://user-images.githubusercontent.com/56304084/202604431-f180522e-59b5-475b-8e72-7017d09936be.png)

 > 2. - `Seleccionamos el cliente/mascota al que se le cargaran los datos.`
![2](https://user-images.githubusercontent.com/56304084/202604449-e731f7f6-20f3-4a3b-8e08-9041cd8ada6b.png)

 > 3. - `Ingresamos los datos correspondientes.`
![3](https://user-images.githubusercontent.com/56304084/202604455-a26931b7-a089-42d4-a95d-b422d122a979.png)

 > 4. - `Se podra entonces visualizar los datos ingresados.`
![4](https://user-images.githubusercontent.com/56304084/202604459-03fac84b-8912-4eae-a439-c34afa3c1b97.png)

- ## `Crear Fichas`

> 1. - `Nos dirigimos a la pestaña de paciente.`
![1](https://user-images.githubusercontent.com/56304084/202606124-a4667df7-e78c-478d-badc-1c38b9626aeb.png)

> 2. - `Seleccionamos el cliente/mascota al que se le creara la ficha.`
![2](https://user-images.githubusercontent.com/56304084/202606143-a4a7bf45-d78f-4b30-834d-9822640b4afc.png)

> 3. - `Ingresamos a Nueva Ficha.`
![3](https://user-images.githubusercontent.com/56304084/202606246-f137b105-fe2d-41b4-9898-2a50a3328f64.png)

> 4. - `Ingresamos los datos de la Ficha.`
![4](https://user-images.githubusercontent.com/56304084/202606307-fb9cf9aa-baa9-45fd-b25f-0c53bde95461.png)

> 5. - `Se podrá entonces visualizar la ficha creada.`
![5](https://user-images.githubusercontent.com/101751763/202611255-c623db85-b409-49a3-8cb7-116431174ac1.png)

- ## `Crear Mascota`

> 1. - `Rellenamos con los datos correspondientes.`
![1](https://user-images.githubusercontent.com/101751763/202610036-e0a9b994-3cf8-44a2-afab-5ac6287bb8bc.png)

> 2. - `Una ves cargada podemos visualizar la mascota.`
![2](https://user-images.githubusercontent.com/101751763/202612949-e3dac7c0-fea7-4683-b5f1-888b6656b924.png)

# Extras

En síntesis, el programa cuenta con las funciones necesarias para que funcione correctamente. A su vez, estas funciones están bien detalladas para que su edición sea lo más amena posible.
La mayoría de las funciones se basan en la metodología CRUD (En español crear, visualizar, cargar y borrar respectivamente) de los sitios dinámicos.
Para finalizar, es importante recordar que para la correcta edición del programa, se necesita hacer uso de un editor de código especializado.