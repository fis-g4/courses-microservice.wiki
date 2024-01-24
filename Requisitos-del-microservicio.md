Este microservicio cubre los requisitos de dos servicios que ofrece.

## Reviews

1. *Gestión de reseñas*: Este microservicio debe gestionar las CRUD (creación, lectura, actualización y borrado) de reseñas.
```javascript
router.get('/:id', async (req, res) => {
    console.log("El id es: "+req.params.id);
    let review;
    try {
        review = await Review.findById(req.params.id);
    } catch (error) {
        return res.status(404).send("Reseña no encontrada");
    }
    
    if (!review) {
        return res.status(404).send('Reseña no encontrada');
    }

    res.status(200).send(review);
});

router.put('/:id', async (req, res) => {
  let decodedToken: IUser = await getPayloadFromToken(
    getTokenFromRequest(req) ?? ''
  )
  const username: string = decodedToken.username
  // Validar la existencia del curso
  if (req.body.course && !mongoose.isValidObjectId(req.body.course)) {
    return res.status(400).send('ID de curso no válido');
  }

  // Validar la existencia del creador (usuario)
  if (req.body.creator && !mongoose.isValidObjectId(req.body.creator)) {
    return res.status(400).send('ID de usuario no válido');
  }

  // Validar la existencia del material
  if (req.body.material && !mongoose.isValidObjectId(req.body.material)) {
    return res.status(400).send('ID de material no válido');
  }
    let review
    try {
      review = await Review.findById(req.params.id);
    }
    catch (error) {
      return res.status(404).send("Reseña no encontrada")
    }
    if (!review) {
    return res.status(404).send('Reseña no encontrada');
    }

    // Actualizar las propiedades según lo que venga en el cuerpo de la solicitud

    review.set({
      title: req.body.title, 
      description: req.body.description, 
      score: req.body.score,
      course: req.body.course,
      material: req.body.material,
      creator: username
    });
    await review.save();
    const courseId = req.body.course;
    const course = await Course.findById(courseId);
    if (course) {
      const reviews = await Review.find({ course : courseId })

      let total_rating = 0
      let total_reviews = 0
      for (let review of reviews) {
          total_rating += review.rating
          total_reviews += 1
      }
      if (total_reviews > 0) {
        course.score = total_rating / total_reviews;
      }
      await course.save();
    }

    res.status(201).send(review);
});

router.delete('/remove/:id', async (req, res) => {
  let review
  try {
    review = await Review.findById(req.params.id);
  }
  catch (error) {
    return res.status(404).send('Reseña no encontrada');
  }
  if (!review) {
    return res.status(404).send('Reseña no encontrada');
  }

  await review.deleteOne();
  res.status(204).send();
});

router.post('/new', async (req, res) => {
    try {
        let decodedToken: IUser = await getPayloadFromToken(
            getTokenFromRequest(req) ?? ''
        );
        const username: string = decodedToken.username;

        // Verificar que el cuerpo de la solicitud no esté vacío
        if (!req.body || Object.keys(req.body).length === 0) {
            return res
                .status(400)
                .send('Cuerpo de solicitud vacío o sin campos requeridos');
        }

        // Validar la existencia del curso
        if (
            req.body.type === 'COURSE' &&
            req.body.course &&
            !mongoose.isValidObjectId(req.body.course)
        ) {
            return res.status(400).send('ID de curso no válido');
        }

        // Validar la existencia del creador (usuario)
        if (req.body.creator === null || req.body.creator === '') {
            return res.status(400).send('ID de usuario no válido');
        }

        // Validar la existencia del material
        if (
            req.body.type === 'MATERIAL' &&
            req.body.material &&
            !mongoose.isValidObjectId(req.body.material)
        ) {
            return res.status(400).send('ID de material no válido');
        }

        // Si todas las validaciones son exitosas, construir y guardar la revisión
        const review = Review.build({
            type: req.body.type,
            user: req.body.user,
            title: req.body.title,
            description: req.body.description,
            rating: req.body.rating,
            course: req.body.course,
            material: req.body.material,
            creator: username,
        });
        await review.save();

        if (req.body.type === 'COURSE') {
            const courseId = req.body.course;
            const course = await Course.findById(courseId);
            if (course) {
                const reviews = await Review.find({ course: courseId });

                let total_rating = 0;
                let total_reviews = 0;
                for (let review of reviews) {
                    total_rating += review.rating;
                    total_reviews += 1;
                }
                if (total_reviews > 0) {
                    course.score = total_rating / total_reviews;
                }
                await course.save();
            }
        }

        res.status(201).send(review);
    } catch (error) {
        console.error(error);
        res.status(500).send('Error al crear la revisión');
    }
});
```
2. *Asociación de reseñas*: Cada reseña debe estar vinculada a un curso o a un usuario. Únicamente en backend, una reseña también puede estar asociada a un material. La media de las evaluaciones de todas las reseñas determina la puntuación de un curso o usuario.
```javascript
router.get('/course/:courseId', async (req, res) => {
  try {
      console.log('Populating DB...');
      const reviews = await Review.find({ course: req.params.courseId });
      res.status(200).send(reviews);
  } catch (error) {
      console.error(error);
      res.status(500).send('Error al obtener las reseñas por curso');
  }
});

router.get('/user/:username', async (req, res) => {
  try {
      const reviews = await Review.find({ user: req.params.username });
      res.status(200).send(reviews);
  } catch (error) {
      console.error(error);
      res.status(500).send('Error al obtener las reseñas por usuario');
  }
});

router.get('/creator/:username', async (req, res) => {
  try {
      const reviews = await Review.find({ creator: req.params.username });
      res.status(200).send(reviews);
  } catch (error) {
      console.error(error);
      res.status(500).send('Error al obtener las reseñas por creador');
  }
});
```
3. *Listado de reseñas*: Todas las reseñas asociadas a un curso o usuario deben ser accesibles y visibles en el frontend.
```javascript
router.get('/', async (req, res) => {
try {
    const reviews = await Review.find({});
    res.status(200).send(reviews);
} catch (error) {
    console.error(error);
    res.status(500).send('Error al obtener las reseñas');
}
});
```
4. *Actualizar puntuación media de un curso*: Los cursos muestran varias veces su puntuación, por lo que su implementación se ha hecho a conciencia en esta parte del microservicio.
Este código puede encontrarse en varias CRUD de este microservicio.
```javascript
if (course) {
      const reviews = await Review.find({ course : courseId })

      let total_rating = 0
      let total_reviews = 0
      for (let review of reviews) {
          total_rating += review.rating
          total_reviews += 1
      }
      if (total_reviews > 0) {
        course.score = total_rating / total_reviews;
      }
      await course.save();
    }
```

## Courses

1. *Gestión de cursos*: Este microservicio debe gestionar las CRUD (creación, lectura, actualización y borrado) de cursos.
```javascript
router.get('/:courseId', async (req: Request, res: Response) => {
    let decodedToken: IUser = await getPayloadFromToken(
        getTokenFromRequest(req) ?? ''
    )
    const username: string = decodedToken.username

    const firstName: string = decodedToken.firstName
    const lastName: string = decodedToken.lastName
    const profilePicture: string = decodedToken.profilePicture
    
    const materializedView = await MaterializedView.findOne({ username : username })
    if (materializedView) {
      materializedView.username = username;
      materializedView.firstName = firstName;
      materializedView.lastName = lastName;
      materializedView.profilePicture = profilePicture;
      
      await materializedView.save();
    }
    else {
      const newMaterializedView = MaterializedView.build({
        firstName: firstName,
        lastName: lastName,
        username: username,
        profilePicture: profilePicture,
      });
  
      await newMaterializedView.save()
    }

    const courseId = req.params.courseId;
    let course
    try {
      course = await Course.findById(courseId)
    }
    catch (error) {
      return res.status(404).send("Course couldn't be found")
    }
    if (course)
      return res.status(200).json(course)
    else
      return res.status(404).json({ error: 'Course not found' });
})

router.post('/new', async (req: Request, res: Response) => {
  let decodedToken: IUser = await getPayloadFromToken(
    getTokenFromRequest(req) ?? ''
  )
  const username: string = decodedToken.username

  const firstName: string = decodedToken.firstName
  const lastName: string = decodedToken.lastName
  const profilePicture: string = decodedToken.profilePicture

  const materializedView = await MaterializedView.findOne({ username : username })
  if (materializedView) {
    materializedView.username = username;
    materializedView.firstName = firstName;
    materializedView.lastName = lastName;
    materializedView.profilePicture = profilePicture;

    await materializedView.save();
  }
  else {
    const newMaterializedView = MaterializedView.build({
      firstName: firstName,
      lastName: lastName,
      username: username,
      profilePicture: profilePicture,
    });

    await newMaterializedView.save()
  }

  const { name, description, price, categories, language }: CourseFormInputs = req.body

  const course = Course.build({
    name: name, 
    description: description, 
    price: price,
    categories: categories,
    language: language,
    creator: username,
    score: 3,
    access: [],
    classes: [],
    materials: [],
  });

  await course.save();

  return res.status(201).send('Course created!')
})

router.put('/:courseId', async (req: Request, res: Response) => {
  let decodedToken: IUser = await getPayloadFromToken(
    getTokenFromRequest(req) ?? ''
  )
  const username: string = decodedToken.username

  const firstName: string = decodedToken.firstName
  const lastName: string = decodedToken.lastName
  const profilePicture: string = decodedToken.profilePicture

  const materializedView = await MaterializedView.findOne({ username : username })
  if (materializedView) {
    materializedView.username = username;
    materializedView.firstName = firstName;
    materializedView.lastName = lastName;
    materializedView.profilePicture = profilePicture;
    
    await materializedView.save();
  }
  else {
    const newMaterializedView = MaterializedView.build({
      firstName: firstName,
      lastName: lastName,
      username: username,
      profilePicture: profilePicture,
    });

    await newMaterializedView.save()
  }

  const { name, description, price, categories, language }: CourseFormInputs = req.body
  const courseId = req.params.courseId;

  let course
  try {
    course = await Course.findById(courseId)
  }
  catch (error) {
    return res.status(404).send("Course couldn't be found")
  }
  if (course) {
    course.name = name;
    course.description = description;
    course.price = price;
    course.categories = categories;
    course.language = language;
    course.creator = username;

    await course.save();

    return res.status(201).json(course)
  }
  else {
    return res.status(404).json(course)
  }
})

router.delete('/:courseId', async (req: Request, res: Response) => {
  let decodedToken: IUser = await getPayloadFromToken(
    getTokenFromRequest(req) ?? ''
  )
  const username: string = decodedToken.username

  const firstName: string = decodedToken.firstName
  const lastName: string = decodedToken.lastName
  const profilePicture: string = decodedToken.profilePicture

  const materializedView = await MaterializedView.findOne({ username : username })
  if (materializedView) {
    materializedView.username = username;
    materializedView.firstName = firstName;
    materializedView.lastName = lastName;
    materializedView.profilePicture = profilePicture;
    
    await materializedView.save();
  }
  else {
    const newMaterializedView = MaterializedView.build({
      firstName: firstName,
      lastName: lastName,
      username: username,
      profilePicture: profilePicture,
    });

    await newMaterializedView.save()
  }

  const courseId = req.params.courseId;
  
  let course
  try {
    course = await Course.findById(courseId)
  }
  catch (error) {
    return res.status(404).send("Course couldn't be found")
  }

  let classIds: string[] = []
  let materialIds: string[] = []

  if (course) {
      classIds = course.classes
      materialIds = course.materials
  }

  const data = {
      courseId,
      classIds,
      materialIds,
  }

  await sendMessage(
      'learning-microservice',
      'notificationDeleteCourse',
      process.env.API_KEY ?? '',
      JSON.stringify(data)
  )

  await Course.deleteOne({ _id : courseId })

  return res.status(200).send("Course deleted!")
})
```
2. *Listado de cursos*: Los cursos se listan de distintas formas en 4 situaciones:
   1. Mejores cursos: Mostrados en la landing page, previo a la autenticación.
   2. Cursos por categoría: Para cada categoría posible, muestra la cantidad de cursos de cada una en la landing page, previo a la autenticación.
   3. Listado de cursos no accesibles: Los cursos no accesibles por el usuario deben ser visibles en la pestaña "Home". Un curso no es accesible si el usuario no ha comprado el curso, si el curso no es gratuito o si el usuario no ha creado el curso.
   4. Listado de cursos accesibles: Estos cursos estarán disponibles en la pestaña "My Courses". 
```javascript
router.get('/best', async (req: Request, res: Response) => {
  const courses = await Course.find().sort({ score: -1 }).limit(6);

    const modifiedCourses = await Promise.all(
      courses.map(async (course) => {
        const user = await MaterializedView.findOne({ username: course.creator });
        if (user) {
          return {
            ...course.toObject(),
            creator: user.firstName + ' ' + user.lastName,
          };
        } else {
          return {
            course,
          };
        }
      })
    );

    return res.status(200).json(modifiedCourses);
})

router.get('/categories', async (req: Request, res: Response) => {
  
  const courses = await Course.find({});

  // Create an empty dictionary to store category counts
  const categoryCounts: { [key: string]: number } = {};

  // Iterate through each course
  courses.forEach((course) => {
    // Iterate through each category in the course
    course.categories.forEach((category) => {
      // Update the count in the dictionary
      categoryCounts[category] = (categoryCounts[category] || 0) + 1;
    });
  });

  return res.status(200).json(categoryCounts);
})

router.get('/list', async (req: Request, res: Response) => {
  let decodedToken: IUser = await getPayloadFromToken(
    getTokenFromRequest(req) ?? ''
  )
  const username: string = decodedToken.username
  const firstName: string = decodedToken.firstName
  const lastName: string = decodedToken.lastName
  const profilePicture: string = decodedToken.profilePicture

  const materializedView = await MaterializedView.findOne({ username : username })
  if (materializedView) {
    materializedView.username = username;
    materializedView.firstName = firstName;
    materializedView.lastName = lastName;
    materializedView.profilePicture = profilePicture;
    
    await materializedView.save();
  }
  else {
    const newMaterializedView = MaterializedView.build({
      firstName: firstName,
      lastName: lastName,
      username: username,
      profilePicture: profilePicture,
    });

    await newMaterializedView.save()
  }

  let filters: { [key: string]: any } = {};

  // Loop through query parameters
  Object.keys(req.query).forEach((key) => {
      if (key === 'categories' || key === 'otherListAttribute') {
        // @ts-ignore
        filters[key] = { $all: Array.isArray(req.query[key]) ? req.query[key].split(" ") : req.query[key].split(" ") };
      } else if (key === 'textQuery' || key === 'otherTypeQuery') {
        filters.$or = [
          // @ts-ignore
          { name: { $regex: new RegExp(req.query[key], 'i') } },
          // @ts-ignore
          { description: { $regex: new RegExp(req.query[key], 'i') } },
        ]
      }
      else {
        // If it's a single value attribute, directly assign the value
        filters[key] = req.query[key];
      }
  });

  const courses = await Course.find(filters);

  return res.status(200).json(courses);
})
```
3. *Accesibilidad a un curso*: Este microservicio gestiona el acceso a los cursos. Recibe mensajes a través de Rabbitmq del microservicio de pagos para determinar qué usuario tiene acceso a qué curso.
```javascript
if (operationId === 'publishNewCourseAccess') {
        const username = messageContent.username
        const courseId = messageContent.courseId

        const course = await Course.findById(courseId)
        if (course) {
            if (!course.access.includes(username)) {
                course.access.push(username)
                await course.save()
            }
        }
}
```
4. *Correlación de cada curso con cada clase o material*: Este microservicio se comunica con learning para asegurar la coherencia de los cursos con las clases y materiales, donde cada curso tiene una serie de clases y materiales asociados, y tanto este microservicio como el de learning necesitan asegurarse de que estas asociaciones son correctas.
```javascript
if (operationId === 'responseAppClassesAndMaterials') {
        const courseId = messageContent.courseId
        const classes = messageContent.classIds
        const materials = messageContent.materialIds
        
        await redisClient.set(courseId + " classes", classes, { EX: FIVE_HOURS })
        await redisClient.set(courseId + " materials", materials, { EX: FIVE_HOURS })
} else if (operationId === 'notificationNewClass') {
        const classId = messageContent.classId
        const courseId = messageContent.courseId

        const course = await Course.findById(courseId)
        if (course) {
            if (!course.classes.includes(classId)) {
                course.classes.push(classId)
                await course.save()
            }
        }
    } else if (operationId === 'notificationDeleteClass') {
        const classId = messageContent.classId
        const courseId = messageContent.courseId

        const course = await Course.findById(courseId)
        if (course) {
            if (!course.classes.includes(classId)) {
                course.classes.filter(item => item != classId)
                await course.save()
            }
        }
    } else if (operationId === 'notificationAssociateMaterial') {
        const materialId = messageContent.materialId
        const courseId = messageContent.courseId

        const course = await Course.findById(courseId)
        if (course) {
            if (!course.materials.includes(materialId)) {
                course.materials.push(materialId)
                await course.save()
            }
        }
    } else if (operationId === 'notificationDisassociateMaterial') {
        const materialId = messageContent.materialId
        const courseId = messageContent.courseId

        const course = await Course.findById(courseId)
        if (course) {
            if (!course.materials.includes(materialId)) {
                course.materials.filter(item => item != materialId)
                await course.save()
            }
        }
    }
}
router.delete('/:courseId', async (req: Request, res: Response) => {
...
  await sendMessage(
      'learning-microservice',
      'notificationDeleteCourse',
      process.env.API_KEY ?? '',
      JSON.stringify(data)
  )
...
}
```