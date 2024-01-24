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

Estos endpoints se utilizan para realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en reseñas, y también para obtener reseñas específicas o filtradas por curso, usuario o creador