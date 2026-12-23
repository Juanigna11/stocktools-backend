# StockTools — Diseño del modelo de datos

**Trabajo Práctico Intermedio**


---

## 1. Dominio

**StockTools** es una tienda online de herramientas e insumos para ferreterías y corralones: los **clientes** navegan el catálogo, guardan favoritos y arman pedidos que se envían por WhatsApp, y el **administrador** gestiona productos, categorías, marcas y el estado de los pedidos.

### Entidades obligatorias aplicadas al dominio

| Colección en StockTools | Por qué |
|---|---|---|
| Usuarios (con roles) | `usuarios` | Clientes y administradores. El campo `rol` los diferencia. |
| Entidad Principal | `productos` | Es lo que la tienda gestiona y vende. |
| Entidad Referenciada | `categorias` | Cada producto pertenece a una categoría (Taladros, Amoladoras, etc.). |

Colecciones adicionales: `marcas` (segunda referencia de productos) y `pedidos` (relaciona usuarios con productos). **Total: 5 colecciones.**

---

## 2. Diagrama del modelo

```mermaid
erDiagram
    CATEGORIAS ||--o{ PRODUCTOS : "clasifica (1:N)"
    MARCAS     ||--o{ PRODUCTOS : "fabrica (1:N)"
    USUARIOS   ||--o{ PEDIDOS   : "realiza (1:N)"
    USUARIOS   }o--o{ PRODUCTOS : "favoritos (N:M)"
    PEDIDOS    }o--o{ PRODUCTOS : "items embebidos (N:M)"

    USUARIOS {
        ObjectId _id PK
        String nombre
        String email UK
        String password
        String rol "admin | cliente"
        String telefono
        Array favoritos "ObjectId[] -> productos"
        Boolean activo
        Date createdAt
        Date updatedAt
    }

    CATEGORIAS {
        ObjectId _id PK
        String nombre UK
        String descripcion
        Boolean activa
        Date createdAt
        Date updatedAt
    }

    MARCAS {
        ObjectId _id PK
        String nombre UK
        String logo
        Boolean activa
        Date createdAt
        Date updatedAt
    }

    PRODUCTOS {
        ObjectId _id PK
        String nombre
        Number precio
        Number precioAnterior "opcional"
        Number cuotas
        Number stock
        String imagen
        String etiqueta "opcional"
        Boolean destacado
        Boolean activo
        ObjectId categoria FK "-> categorias"
        ObjectId marca FK "-> marcas"
        Date createdAt
        Date updatedAt
    }

    PEDIDOS {
        ObjectId _id PK
        ObjectId usuario FK "-> usuarios"
        Array items "Object[] embebidos"
        Object direccionEntrega "embebido"
        Number total
        Boolean envioGratis
        String estado "pendiente | confirmado | enviado | entregado | cancelado"
        String canal "whatsapp | web"
        Date createdAt
        Date updatedAt
    }
```

> Formato Mermaid, para que se dibuje el diagrama.

### Detalle de campos y tipos

#### `usuarios`
| Campo | Tipo | Detalle |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `nombre` | String | Obligatorio |
| `email` | String | Obligatorio, único, en minúsculas |
| `password` | String | Obligatorio. Se guarda **encriptada** (hash bcrypt), nunca en texto plano |
| `rol` | String | `"admin"` o `"cliente"`. Por defecto `"cliente"` |
| `telefono` | String | Texto (no Number) porque lleva `+`, y no se hacen cuentas con él |
| `favoritos` | Array de ObjectId | Referencias a `productos` |
| `activo` | Boolean | Permite dar de baja sin borrar. Por defecto `true` |
| `createdAt` / `updatedAt` | Date | Automáticos (`timestamps` de Mongoose) |

#### `categorias`
| Campo | Tipo | Detalle |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `nombre` | String | Obligatorio, único |
| `descripcion` | String | Opcional |
| `activa` | Boolean | Por defecto `true` |
| `createdAt` / `updatedAt` | Date | Automáticos |

#### `marcas`
| Campo | Tipo | Detalle |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `nombre` | String | Obligatorio, único |
| `logo` | String | Ruta de la imagen |
| `activa` | Boolean | Por defecto `true` |
| `createdAt` / `updatedAt` | Date | Automáticos |

#### `productos`
| Campo | Tipo | Detalle |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `nombre` | String | Obligatorio |
| `precio` | Number | Obligatorio, mayor a 0 (en pesos) |
| `precioAnterior` | Number | Opcional. Si existe, el front muestra el descuento |
| `cuotas` | Number | Cuotas sin interés. `0` = no ofrece |
| `stock` | Number | Unidades disponibles. Mínimo 0 |
| `imagen` | String | Ruta de la imagen |
| `etiqueta` | String | Opcional ("Más vendido", "Nuevo"…) |
| `destacado` | Boolean | `true` = aparece en el inicio |
| `activo` | Boolean | Ocultar un producto sin borrarlo |
| `categoria` | ObjectId | **Obligatorio.** Referencia a `categorias` |
| `marca` | ObjectId | **Obligatorio.** Referencia a `marcas` |
| `createdAt` / `updatedAt` | Date | Automáticos |

#### `pedidos`
| Campo | Tipo | Detalle |
|---|---|---|
| `_id` | ObjectId | Generado por MongoDB |
| `usuario` | ObjectId | **Obligatorio.** Referencia a `usuarios` |
| `items` | Array de Object (embebido) | Cada item: `producto` (ObjectId), `nombre` (String), `precioUnitario` (Number), `cantidad` (Number), `subtotal` (Number) |
| `direccionEntrega` | Object (embebido) | `calle`, `ciudad`, `provincia`, `codigoPostal` (todos String) |
| `total` | Number | Suma de los subtotales |
| `envioGratis` | Boolean | `true` si el total supera el mínimo de envío gratis |
| `estado` | String | `pendiente`, `confirmado`, `enviado`, `entregado` o `cancelado` |
| `canal` | String | `whatsapp` o `web` |
| `createdAt` / `updatedAt` | Date | Automáticos |

### Relaciones

| Relación | Cardinalidad | Cómo se implementa |
|---|---|---|
| Categoría → Productos | 1:N | `productos.categoria` guarda el `_id` de la categoría |
| Marca → Productos | 1:N | `productos.marca` guarda el `_id` de la marca |
| Usuario → Pedidos | 1:N | `pedidos.usuario` guarda el `_id` del usuario |
| Usuario ↔ Productos (favoritos) | N:M | `usuarios.favoritos` es un array de `_id` de productos |
| Pedido ↔ Productos | N:M | Cada item embebido guarda el `_id` del producto + una copia de sus datos |

---

## 3. Embeber vs. referenciar

### Por qué `categorias` va en una colección aparte (referencia)

1. **Se reutiliza.** Una misma categoría ("Medición", "Taladros") la comparten muchos productos. Si se embebiera, el mismo dato estaría copiado en cada producto.
2. **Se actualiza en un solo lugar.** Si se renombra "Medición" a "Medición y nivelación", se cambia un solo documento y todos los productos lo reflejan. Embebida, habría que actualizar producto por producto, con riesgo de que algunos queden con el nombre viejo.
3. **Evita inconsistencias.** En la versión actual del sitio, la categoría es un texto escrito a mano en cada producto: un error de tipeo ("Medicion" sin tilde) crea una categoría "nueva" sin querer. Con una referencia, solo se puede asignar una categoría que exista.
4. **Tiene vida propia.** Las categorías se listan solas (para el menú y los filtros del catálogo) y se pueden crear antes de tener productos. Eso es natural en su propia colección.

**Lo mismo aplica a `marcas`.** Además, hoy el catálogo vende productos de Stanley pero esa marca no figura en la lista de marcas del sitio. Con una colección `marcas` referenciada, esa inconsistencia no podría ocurrir.

**Y a `pedidos.usuario`:** el usuario existe independientemente de sus pedidos, tiene muchos y sus datos (email, teléfono) pueden cambiar. Por eso el pedido solo guarda su `_id`.

### Embeber (y por qué)

**Los items del pedido (`pedidos.items`).** Cada item guarda el `_id` del producto (para poder consultarlo) **y además una copia** del nombre y del precio al momento de la compra:

- Un pedido es un **registro histórico**: si mañana el taladro sube de $85.000 a $95.000, el pedido de ayer tiene que seguir mostrando lo que pagó el cliente. Si solo se guardara la referencia, el pedido viejo mostraría el precio nuevo.
- Los items **siempre se leen junto con su pedido**: nunca se busca "un item suelto".

**La dirección de entrega (`pedidos.direccionEntrega`).** Es la dirección *de ese envío*: no se reutiliza en otro lado, se lee siempre con el pedido y no debe cambiar si el cliente después se muda.

**Resumen de criterio:** se **referencia** lo que se comparte, cambia y tiene vida propia (categorías, marcas, usuarios). Se **embebe** lo que pertenece a un solo documento, se lee siempre con él y debe quedar "congelado" en el tiempo (items y dirección de un pedido).

---

## 4. Índices propuestos

MongoDB crea automáticamente un índice único en `_id` en todas las colecciones. La propuesta es:

| Colección | Índice | Tipo | Para qué sirve |
|---|---|---|---|
| `usuarios` | `{ email: 1 }` | Único | No permitir dos cuentas con el mismo email y acelerar el login (que busca por email). |
| `categorias` | `{ nombre: 1 }` | Único | No permitir categorías duplicadas. |
| `marcas` | `{ nombre: 1 }` | Único | No permitir marcas duplicadas. |
| `productos` | `{ categoria: 1 }` | Simple | Acelerar el filtro del catálogo por categoría. |
| `productos` | `{ marca: 1 }` | Simple | Acelerar el filtro por marca. |
| `productos` | `{ destacado: 1, activo: 1 }` | Compuesto | Traer rápido los productos destacados y activos que se muestran en el inicio. |
| `productos` | `{ nombre: "text" }` | De texto | Permitir el buscador del sitio (por ejemplo, buscar "taladro"). |
| `pedidos` | `{ usuario: 1, createdAt: -1 }` | Compuesto | Mostrar el historial de pedidos de un cliente, del más nuevo al más viejo. |
| `pedidos` | `{ estado: 1 }` | Simple | Que el admin filtre pedidos por estado (por ejemplo, ver los "pendientes"). |

---

## 5. Documentos de ejemplo

Los documentos están en formato **MongoDB Extended JSON** (el que exporta MongoDB Compass): `{"$oid": "..."}` indica un ObjectId y `{"$date": "..."}` una fecha. **Todas las referencias apuntan a documentos que existen** en las otras colecciones.

### `categorias`
```json
[
  {
    "_id": { "$oid": "665f0a000000000000000c01" },
    "nombre": "Taladros",
    "descripcion": "Taladros percutores, atornilladores e inalámbricos",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000c02" },
    "nombre": "Amoladoras",
    "descripcion": "Amoladoras angulares eléctricas e inalámbricas",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000c03" },
    "nombre": "Medición",
    "descripcion": "Cintas métricas, niveles y medidores láser",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000c04" },
    "nombre": "Sets",
    "descripcion": "Maletines y juegos de herramientas",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000c05" },
    "nombre": "Llaves",
    "descripcion": "Llaves combinadas, de impacto y accesorios",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  }
]
```

### `marcas`
```json
[
  {
    "_id": { "$oid": "665f0a000000000000000b01" },
    "nombre": "Bosch",
    "logo": "/assets/bosch.png",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000b02" },
    "nombre": "Barovo",
    "logo": "/assets/images.jpeg",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000b03" },
    "nombre": "Total",
    "logo": "/assets/total.png",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000b04" },
    "nombre": "Milwaukee",
    "logo": "/assets/milwakie.jpeg",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000b05" },
    "nombre": "Stanley",
    "logo": "/assets/stanley.png",
    "activa": true,
    "createdAt": { "$date": "2026-12-01T10:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T10:00:00.000Z" }
  }
]
```

### `productos`
```json
[
  {
    "_id": { "$oid": "665f0a000000000000000d01" },
    "nombre": "Taladro percutor 700w",
    "precio": 85000,
    "precioAnterior": 95000,
    "cuotas": 6,
    "stock": 24,
    "imagen": "/assets/taladro bosch.png",
    "etiqueta": "Más vendido",
    "destacado": true,
    "activo": true,
    "categoria": { "$oid": "665f0a000000000000000c01" },
    "marca": { "$oid": "665f0a000000000000000b01" },
    "createdAt": { "$date": "2026-12-02T09:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-02T09:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000d02" },
    "nombre": "Amoladora angular 9\" 2000w",
    "precio": 72000,
    "precioAnterior": 84000,
    "cuotas": 6,
    "stock": 15,
    "imagen": "/assets/7863051-1-amoladora-angular-bosch-9-pulgadas-gws-20-230-2000w-02f5c21ff429ed893715955344651538-640-0.jpg",
    "destacado": true,
    "activo": true,
    "categoria": { "$oid": "665f0a000000000000000c02" },
    "marca": { "$oid": "665f0a000000000000000b01" },
    "createdAt": { "$date": "2026-12-02T09:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-02T09:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000d03" },
    "nombre": "Llave de impacto inalámbrica 380Nm con valija",
    "precio": 91000,
    "cuotas": 12,
    "stock": 4,
    "imagen": "/assets/60765545_tmpmcrssycc.jpg.1600x0_q85_crop-smart.jpg",
    "etiqueta": "Nuevo",
    "destacado": true,
    "activo": true,
    "categoria": { "$oid": "665f0a000000000000000c05" },
    "marca": { "$oid": "665f0a000000000000000b02" },
    "createdAt": { "$date": "2026-12-02T09:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-02T09:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000d04" },
    "nombre": "Cinta métrica 8m",
    "precio": 7200,
    "cuotas": 0,
    "stock": 95,
    "imagen": "/assets/cinta-metrica.png",
    "destacado": false,
    "activo": true,
    "categoria": { "$oid": "665f0a000000000000000c03" },
    "marca": { "$oid": "665f0a000000000000000b05" },
    "createdAt": { "$date": "2026-12-02T09:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-02T09:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000d05" },
    "nombre": "Maletín de herramientas 120 piezas",
    "precio": 56000,
    "cuotas": 6,
    "stock": 14,
    "imagen": "/assets/images (5).jpeg",
    "destacado": false,
    "activo": true,
    "categoria": { "$oid": "665f0a000000000000000c04" },
    "marca": { "$oid": "665f0a000000000000000b03" },
    "createdAt": { "$date": "2026-12-02T09:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-02T09:00:00.000Z" }
  }
]
```

### `usuarios`
> Las contraseñas de ejemplo están representadas como un hash bcrypt (no son contraseñas reales).

```json
[
  {
    "_id": { "$oid": "665f0a000000000000000a01" },
    "nombre": "Administrador StockTools",
    "email": "admin@stocktools.com",
    "password": "$2b$10$ejemploHashAdmin.NoEsUnaClaveReal000000000000000000",
    "rol": "admin",
    "telefono": "+5493510000001",
    "favoritos": [],
    "activo": true,
    "createdAt": { "$date": "2026-12-01T09:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-01T09:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000a02" },
    "nombre": "Ferretería El Tornillo",
    "email": "compras@eltornillo.com",
    "password": "$2b$10$ejemploHashCliente1.NoEsUnaClaveReal0000000000000000",
    "rol": "cliente",
    "telefono": "+5493510000002",
    "favoritos": [
      { "$oid": "665f0a000000000000000d01" },
      { "$oid": "665f0a000000000000000d03" }
    ],
    "activo": true,
    "createdAt": { "$date": "2026-12-03T14:30:00.000Z" },
    "updatedAt": { "$date": "2026-12-05T11:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000a03" },
    "nombre": "Corralón Los Andes",
    "email": "pedidos@corralonlosandes.com",
    "password": "$2b$10$ejemploHashCliente2.NoEsUnaClaveReal0000000000000000",
    "rol": "cliente",
    "telefono": "+5493510000003",
    "favoritos": [
      { "$oid": "665f0a000000000000000d04" }
    ],
    "activo": true,
    "createdAt": { "$date": "2026-12-04T16:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-04T16:00:00.000Z" }
  }
]
```

### `pedidos`
```json
[
  {
    "_id": { "$oid": "665f0a000000000000000e01" },
    "usuario": { "$oid": "665f0a000000000000000a02" },
    "items": [
      {
        "producto": { "$oid": "665f0a000000000000000d01" },
        "nombre": "Taladro percutor 700w",
        "precioUnitario": 85000,
        "cantidad": 2,
        "subtotal": 170000
      },
      {
        "producto": { "$oid": "665f0a000000000000000d04" },
        "nombre": "Cinta métrica 8m",
        "precioUnitario": 7200,
        "cantidad": 5,
        "subtotal": 36000
      }
    ],
    "direccionEntrega": {
      "calle": "Av. Colón 1234",
      "ciudad": "Córdoba",
      "provincia": "Córdoba",
      "codigoPostal": "5000"
    },
    "total": 206000,
    "envioGratis": true,
    "estado": "entregado",
    "canal": "whatsapp",
    "createdAt": { "$date": "2026-12-06T10:15:00.000Z" },
    "updatedAt": { "$date": "2026-12-09T17:40:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000e02" },
    "usuario": { "$oid": "665f0a000000000000000a03" },
    "items": [
      {
        "producto": { "$oid": "665f0a000000000000000d05" },
        "nombre": "Maletín de herramientas 120 piezas",
        "precioUnitario": 56000,
        "cantidad": 1,
        "subtotal": 56000
      }
    ],
    "direccionEntrega": {
      "calle": "Ruta 20 km 8",
      "ciudad": "Villa Carlos Paz",
      "provincia": "Córdoba",
      "codigoPostal": "5152"
    },
    "total": 56000,
    "envioGratis": true,
    "estado": "pendiente",
    "canal": "whatsapp",
    "createdAt": { "$date": "2026-12-15T12:00:00.000Z" },
    "updatedAt": { "$date": "2026-12-15T12:00:00.000Z" }
  },
  {
    "_id": { "$oid": "665f0a000000000000000e03" },
    "usuario": { "$oid": "665f0a000000000000000a02" },
    "items": [
      {
        "producto": { "$oid": "665f0a000000000000000d03" },
        "nombre": "Llave de impacto inalámbrica 380Nm con valija",
        "precioUnitario": 91000,
        "cantidad": 1,
        "subtotal": 91000
      }
    ],
    "direccionEntrega": {
      "calle": "Av. Colón 1234",
      "ciudad": "Córdoba",
      "provincia": "Córdoba",
      "codigoPostal": "5000"
    },
    "total": 91000,
    "envioGratis": true,
    "estado": "confirmado",
    "canal": "whatsapp",
    "createdAt": { "$date": "2026-12-18T09:30:00.000Z" },
    "updatedAt": { "$date": "2026-12-18T15:00:00.000Z" }
  }
]
```

### Verificación de consistencia referencial

| Referencia | Valores usados | ¿Existen? |
|---|---|---|
| `productos.categoria` → `categorias._id` | c01, c02, c03, c04, c05 | ✅ |
| `productos.marca` → `marcas._id` | b01, b02, b03, b05 | ✅ |
| `usuarios.favoritos` → `productos._id` | d01, d03, d04 | ✅ |
| `pedidos.usuario` → `usuarios._id` | a02, a03 | ✅ |
| `pedidos.items.producto` → `productos._id` | d01, d03, d04, d05 | ✅ |
