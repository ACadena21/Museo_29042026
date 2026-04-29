<<<<<<< HEAD
# 🦎 Museo de Historia Natural — Guía de la Base de Datos

---

## OPCIÓN A — Sin servidor (lo que ya tienes funcionando)

Abre directamente `index.html` en el navegador. Listo.

El carrito usa `localStorage` del navegador para guardar los datos.
Los productos están hardcodeados en el JS de `tienda.html`.

**Cuándo usarla:** Para el prototipo, presentaciones, cuando no tienes servidor.

---

## OPCIÓN B — Con JSON Server (base de datos real, fácil de usar)

Esto convierte el archivo `db.json` en una API REST que responde peticiones GET, POST, etc.

### 1. Instalar Node.js
Descárgalo de: https://nodejs.org  
Instala la versión LTS (la recomendada).

### 2. Instalar JSON Server
Abre una terminal en la carpeta del proyecto y escribe:

```
npm install -g json-server
```

### 3. Arrancar el servidor
En la terminal, dentro de la carpeta del proyecto:

```
json-server --watch db.json --port 3000
```

Verás algo así:
```
Resources
  http://localhost:3000/productos
  http://localhost:3000/pedidos
  http://localhost:3000/galeria
```

### 4. Cambiar las páginas para que lean de la API

En `tienda.html`, busca esta línea al fondo del script:

```js
// ANTES (datos hardcodeados)
var productos = [ { id:1, nombre: '...', ... } ];
```

Cámbiala por esto:

```js
// DESPUÉS (datos desde la API)
var productos = [];

fetch('http://localhost:3000/productos')
  .then(function(res) { return res.json(); })
  .then(function(data) {
    productos = data;
    renderProductos();
    updateBadge();
  });
```

Haz lo mismo en `galeria.html` para las imágenes:

```js
// ANTES
var items = [ { emoji:'🌌', ... } ];
setArea(urlParam);   // esta línea llama renderGallery() internamente

// DESPUÉS
var items = [];

fetch('http://localhost:3000/galeria')
  .then(function(res) { return res.json(); })
  .then(function(data) {
    items = data;
    setArea(urlParam);
  });
```

### 5. Guardar pedidos en la base de datos

En `tienda.html`, en la función `placeOrder()`, agrega el fetch POST:

```js
function placeOrder() {
  var nuevoPedido = {
    fecha: new Date().toISOString(),
    items: cart,
    total: getTotal()
  };

  fetch('http://localhost:3000/pedidos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(nuevoPedido)
  })
  .then(function(res) { return res.json(); })
  .then(function(pedido) {
    console.log('Pedido guardado con ID:', pedido.id);
    // Mostrar pantalla de éxito
    var modal = document.getElementById('modalContent');
    modal.innerHTML = '<div class="success-modal">...</div>';
    cart = [];
    localStorage.removeItem('museoCartItems');
    updateBadge();
  });
}
```

---

## Endpoints disponibles con JSON Server

| Método | URL                              | Qué hace                        |
|--------|----------------------------------|---------------------------------|
| GET    | /productos                       | Lista todos los productos       |
| GET    | /productos/1                     | Obtiene el producto con id=1    |
| GET    | /productos?cat=libros            | Filtra por categoría            |
| POST   | /pedidos                         | Guarda un nuevo pedido          |
| GET    | /pedidos                         | Lista todos los pedidos         |
| GET    | /galeria?area=universo           | Filtra imágenes por área        |
| PATCH  | /productos/1                     | Actualiza stock del producto 1  |
| DELETE | /productos/1                     | Elimina el producto 1           |

---

## Resumen rápido

```
Sin servidor  →  Abre index.html directo. Datos en localStorage.
Con servidor  →  npm install -g json-server → json-server --watch db.json
```

Para el prototipo escolar o de presentación, la Opción A es suficiente.
La Opción B es para cuando quieras que los pedidos queden guardados de verdad.