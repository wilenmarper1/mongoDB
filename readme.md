//**************//Consultas básicas**//************//

//////////Insertar un documento///////////////////////

db.usuarios.insertOne({
  nombre: "Nuevo Cliente",
  email: "cliente@correo.com",
  rol: "cliente",
  fecha_registro: new Date()
});


////////////////Seleccionar documentos////////////////

*****Obtener todos los usuarios:

db.usuarios.find();


*****Obtener solo nombre y email:

db.usuarios.find({}, { nombre: 1, email: 1, _id: 0 });



///////////////Actualizar un documento///////////////////
db.productos.updateOne(
  { nombre: "Laptop Lenovo" },
  { $set: { stock: 15 } }
);

/////////////Eliminar un documento//////////////////
db.productos.deleteOne({ nombre: "Cable HDMI 2.0" });



//**************//Consultas con filtros y operadores y consultas de agregación**//************//
__________________________________________________________________________________
//Consultas para la colección: categorias//

1. Mostrar todas las categorías ordenadas alfabéticamente
db.categorias.find().sort({ nombre: 1 })

2. Buscar una categoría por nombre
db.categorias.find({ nombre: "Periféricos" })

3. Mostrar solo los nombres de las categorías
db.categorias.find({}, { nombre: 1, _id: 0 })

4. Contar cuántas categorías hay
db.categorias.countDocuments()

5. Buscar categorías cuya descripción incluya la palabra "video"
db.categorias.find({ descripcion: /video/i })


___________________________________________________________________________________

//Consultas para la colección: productos//


1. Buscar todos los productos activos
db.productos.find({ activo: true })

2. Mostrar los productos de una categoría específica
db.productos.find({ categoria_id: "60d5ec49c6d3b4e7a3b0f5e3" })

3. Productos con precio mayor a 1 millón
db.productos.find({ precio: { $gt: 1000000 } })

4. Mostrar nombre y precio ordenados de menor a mayor
db.productos.find({}, { nombre: 1, precio: 1, _id: 0 }).sort({ precio: 1 })

5. Contar cuántos productos hay por categoría
db.productos.aggregate([
  { $group: { _id: "$categoria_id", total: { $sum: 1 } } }
])

_____________________________________________________________________________________

//Consultas para la colección: usuarios//


1. Mostrar todos los usuarios clientes
db.usuarios.find({ rol: "cliente" })

2. Buscar un usuario por correo
db.usuarios.find({ email: "juan.perez@mail.com" })

3. Listar solo nombres y roles
db.usuarios.find({}, { nombre: 1, rol: 1, _id: 0 })

4. Contar cuántos administradores hay
db.usuarios.countDocuments({ rol: "administrador" })

5. Usuarios registrados después de octubre 2025
db.usuarios.find({
  fecha_registro: { $gt: new Date("2025-10-01") }
})

_______________________________________________________________________________________

//Consultas para la colección: ordenes//


1. Mostrar todas las órdenes entregadas
db.ordenes.find({ estado: "entregada" })

2. Órdenes realizadas por un usuario específico
db.ordenes.find({ usuario_id: ObjectId("655768a3e748f3c70f0321a1") })

3. Total recaudado (sumar todos los totales)
db.ordenes.aggregate([
  { $group: { _id: null, total_recaudado: { $sum: "$total" } } }
])

4. Órdenes donde se haya comprado un producto específico
db.ordenes.find({
  "productos.producto_id": ObjectId("60d5ec49c6d3b4e7a3b0f5e1")
})

5. Contar órdenes por estado
db.ordenes.aggregate([
  { $group: { _id: "$estado", total: { $sum: 1 } } }
])