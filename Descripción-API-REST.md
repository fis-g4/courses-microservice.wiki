Nuestro microservicio implementa dos servicios que funcionan como un sistema monolítico, pero interactúa con otros microservicios a través del uso de Rabbitmq.

## Reviews

    1. POST /reviews/new
        Descripción: Crea una nueva reseña.
        Parámetros de solicitud: Se espera un objeto JSON que cumple con el esquema definido.
        Respuestas:
            201: Reseña creada exitosamente.
            400: Error en la solicitud (cuerpo vacío o campos requeridos ausentes).
            500: Error interno del servidor.

    2. GET /reviews
        Descripción: Obtiene todas las reseñas.
        Respuestas:
            200: Revisión recuperada exitosamente. Devuelve un array de reseñas.
            500: Error interno del servidor.

    3. GET /reviews/{id}
        Descripción: Obtiene una reseña por su ID.
        Parámetros de ruta: id - ID de la reseña.
        Respuestas:
            200: Reseña recuperada exitosamente.
            404: Reseña no encontrada.
            500: Error interno del servidor.

    4. PUT /reviews/{id}
        Descripción: Actualiza una reseña por su ID.
        Parámetros de ruta: id - ID de la reseña.
        Parámetros de solicitud: Se espera un objeto JSON que cumple con el esquema definido.
        Respuestas:
            200: Revisión actualizada exitosamente.
            400: Error en la solicitud.
            404: Reseña no encontrada.
            500: Error interno del servidor.

    5. DELETE /reviews/remove/{id}
        Descripción: Elimina una reseña por su ID.
        Parámetros de ruta: id - ID de la reseña.
        Respuestas:
            204: Reseña eliminada exitosamente.
            404: Reseña no encontrada.
            500: Error interno del servidor.

    6. GET /reviews/course/{courseId}
        Descripción: Obtiene todas las reseñas asociadas a un curso por su ID.
        Parámetros de ruta: courseId - ID del curso.
        Respuestas:
            200: Reseñas del curso recuperadas exitosamente.
            500: Error interno del servidor.

    7. GET /reviews/user/{username}
        Descripción: Obtiene todas las reseñas asociadas a un usuario por su nombre de usuario.
        Parámetros de ruta: username - Nombre de usuario.
        Respuestas:
            200: Reseñas del usuario recuperadas exitosamente.
            500: Error interno del servidor.

    8. GET /reviews/creator/{username}
        Descripción: Obtiene todas las reseñas creadas por un usuario por su nombre de usuario.
        Parámetros de ruta: username - Nombre de usuario.
        Respuestas:
            200: Reseñas creadas por el usuario recuperadas exitosamente.
            500: Error interno del servidor.

Estos endpoints se utilizan para realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en reseñas, y también para obtener reseñas específicas o filtradas por curso, usuario o creador.

## Courses

    1. GET /courses/check
        Descripción: Verifica que el servicio de cursos y reseñas esté funcionando correctamente. No requiere autenticación.
        Respuestas:
            200: El servicio de cursos está funcionando correctamente.
              Ejemplo de respuesta: { "message": "The courses service is working properly!" }
            500: Error interno del servidor.

    2. GET /courses/categories

        Descripción: Obtiene recuentos de categorías para los cursos. No requiere autenticación.
        Respuestas:
            200: Recuentos de categorías recuperados exitosamente.
              Ejemplo de respuesta: { "category1": 5, "category2": 10, "category3": 7 }
            500: Error interno del servidor.

    3. GET /courses/best

        Descripción: Obtiene los mejores cursos ordenados por puntuación. No requiere autenticación.
        Respuestas:
            200: Mejores cursos recuperados exitosamente.
              Ejemplo de respuesta: Array de cursos con información detallada.
            500: Error interno del servidor.

    4. POST /courses/new

        Descripción: Crea un nuevo curso.
        Cuerpo de la solicitud: Datos del nuevo curso en formato JSON.
        Respuestas:
            201: Curso creado exitosamente.
            400: Error de validación al guardar.
            500: Error interno del servidor.

    5. GET /courses/list

        Descripción: Obtiene la lista de cursos según los filtros proporcionados.
        Respuestas:
            200: Lista de cursos recuperada exitosamente.
            500: Error interno del servidor.

    6. PUT /courses/{courseId}

        Descripción: Actualiza un curso existente.
        Parámetros de ruta: courseId - ID del curso a actualizar.
        Cuerpo de la solicitud: Nuevos datos del curso en formato JSON.
        Respuestas:
            201: Curso actualizado exitosamente.
            404: Curso no encontrado.
            500: Error interno del servidor.

    7. DELETE /courses/{courseId}

        Descripción: Elimina un curso existente.
        Parámetros de ruta: courseId - ID del curso a eliminar.
        Respuestas:
            200: Curso eliminado exitosamente.
            404: Curso no encontrado.
            500: Error interno del servidor.

    8. GET /courses/{courseId}

        Descripción: Obtiene información detallada de un curso por su ID.
        Parámetros de ruta: courseId - ID del curso a obtener.
        Respuestas:
            200: Curso obtenido exitosamente.
            404: Curso no encontrado.
            500: Error interno del servidor.

    9. GET /courses/{courseId}/classes

        Descripción: Obtiene las clases de un curso específico.
        Parámetros de ruta: courseId - ID del curso del cual obtener las clases.
        Respuestas:
            200: Clases obtenidas exitosamente.
            404: Curso no encontrado.
            500: Error interno del servidor.

    10. GET /courses/{courseId}/materials

        Descripción: Obtiene los materiales de un curso específico.
        Parámetros de ruta: courseId - ID del curso del cual obtener los materiales.
        Respuestas:
            200: Materiales obtenidos exitosamente.
            404: Curso no encontrado.
            500: Error interno del servidor.

Estos endpoints se utilizan para realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en cursos, y también para obtener cursos específicos o filtrados por categoría o lenguaje, además de obtener los mejores cursos.