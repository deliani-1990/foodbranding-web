# Montar la plataforma de costeo para un cliente nuevo
### FoodBranding · instrucciones de arranque para una sesión nueva

> **Para qué es este documento.** Lo mínimo necesario para levantar la Plataforma de
> Costeo con un cliente que no es Drop Coffee. Está escrito para pegarlo al principio
> de una sesión nueva, sin tener que reconstruir contexto.
>
> **Escenario:** menú corto. Si el menú es grande, lo que cambia es el tiempo de captura,
> no el procedimiento.

---

## 1. Lo que hay que entender antes de empezar

La plataforma son **dos piezas separadas**:

| Pieza | Qué es | ¿Se comparte entre clientes? |
| :-- | :-- | :-- |
| **La base de datos** | Un solo proyecto de Supabase, con las tablas `negocios`, `miembros`, `costeos` y `costeos_historial`, protegidas por RLS | **Sí.** Cada cliente es una fila en `negocios`. Nadie ve el costeo de otro |
| **La página** | Un `index.html` de un solo archivo | **No.** Cada cliente lleva el suyo, porque adentro van sus datos de arranque, sus diagramas y sus listas |

**Dónde vive:** repositorio `foodbranding-web`, publicado con GitHub Pages.
Drop Coffee está en `app/`. **Un cliente nuevo va en su propia carpeta**, por ejemplo
`app/nombre-cliente/`, y se entra por `foodbrandingpr.com/app/nombre-cliente`.

**Credenciales que la página lleva adentro y se reutilizan tal cual:**
`Project URL` y la llave `anon public` de Supabase. La llave `service_role` **nunca**
se pone en el HTML ni se manda por chat.

---

## 2. Lo que hay que pedirle al cliente

Esto es la captura. Sin esto no se puede costear.

### Obligatorio

1. **El menú con precios actuales.** Nombre del producto, categoría y precio de venta.
2. **Las recetas de cada producto.** Ingrediente, cantidad y unidad por porción.
   Incluir **el empaque**: vaso, tapa, sleeve, servilleta, envase, bolsa. Es lo que
   más se olvida y lo que más pesa en un negocio de para llevar.
3. **Las facturas o el inventario de compras.** Por cada artículo: nombre, suplidor,
   tamaño del empaque, unidad y precio pagado.
4. **Las preparaciones internas.** Lo que se hace en casa (salsas, batches, aderezos):
   ingredientes, **cuánto rinde** y en qué unidad. El rendimiento es obligatorio.
   Sin él la preparación sale casi gratis y arrastra el costeo entero.
5. **Metas de food cost por categoría.** Un mínimo y un máximo por cada categoría.

### Para que la plataforma sirva completa

6. **Reporte de ventas por artículo del POS**, en CSV. Da el food cost real contra el
   teórico. El formato de Clover ya está programado; otro POS puede necesitar ajuste.
7. **Diagramas de montaje**, si los tiene. Van transcritos a texto, no como imagen.
8. **Fotos de los productos** en PNG con fondo transparente, cuadradas.
9. **Listas de apertura, cierre y limpieza**, si las tiene.
10. **Logo** en PNG con fondo transparente.

### Preguntas de IVU, antes de costear

Ver `claude/Regla-IVU-Costeo-Plataforma.md`.

11. ¿Tiene **Certificado de Revendedor** vigente? Si sí, el IVU no es costo.
12. ¿Tiene **Certificado de Negocio Autorizado** para cobrar 7%?
13. ¿Los precios de menú actuales **incluyen IVU** o van antes?
14. ¿Le compra a algún suplidor que **facture exento** (agricultores, cooperativas)?

---

## 3. El formato de los datos

Todo el costeo entra por un archivo `seed.json`. **Este es el contrato.** Si el archivo
cumple esta forma, la plataforma funciona.

```json
{
  "products": [
    {"id":"p1","n":"Aceite de oliva","sup":"Sam's","qty":101,"u":"oz","price":22.98,"eq":1}
  ],
  "recipes": [
    {"id":"r1","n":"Aioli de ajo","app":"Sándwiches","equipo":"Procesador",
     "yield":32,"yu":"oz","eq":1,
     "proc":"1. ...\n2. ...","alm":"Refrigeración ≤40°F · 5 días",
     "lines":[{"t":"p","r":"p1","p":"p1","q":8,"u":"oz"}]}
  ],
  "cats": [
    {"n":"Sándwiches","min":28,"max":35}
  ],
  "dishes": [
    {"id":"d1","n":"Simple Drop","cat":"Sándwiches","tam":"","pNow":7.75,"pNew":7.75,
     "lines":[{"t":"p","r":"p1","p":"p1","q":1,"u":"oz"},
              {"t":"r","r":"r1","p":"r1","q":1,"u":"oz"}]}
  ]
}
```

**Lo que hay que saber de este formato:**

- `t` es el tipo de línea: `"p"` artículo de inventario, `"r"` receta. Una receta dentro
  de un plato se costea por su rendimiento.
- `eq` es la **equivalencia**: cuántas onzas de volumen ocupa una onza de peso. Sólo hace
  falta cuando la receta pide en una familia de unidades y la compra viene en otra.
  **Nunca se inventa una conversión**: si no se sabe, se deja sin costear y se pregunta.
- Familias de unidades: peso `{oz, lb, g, kg}` · volumen `{ozfl, tsp, tbsp, cup, qt, gal, ml, L}`
  · unidad `{ea}` · área `{sqft}`. Entre familias hace falta `eq`.
- `pNow` es el precio que cobra hoy; `pNew` el sugerido. Al principio van iguales.
- `min` y `max` de la categoría son por ciento de food cost, no decimales. 28, no 0.28.

### Las fórmulas, para poder verificar a mano

```
costo de línea   = (porción convertida) ÷ cantidad del empaque × precio
costo de receta  = costo total ÷ rendimiento × porción
food cost        = costo ÷ precio de venta
```

---

## 4. Lo que hay que cambiar en la construcción

La construcción de Drop Coffee son **37 parches en orden**, en `rebuild.sh`. Para un
cliente nuevo **no se corren todos**. Se dividen así:

| Grupo | Parches | Qué hacer |
| :-- | :-- | :-- |
| **Captura de Drop Coffee** | `build_data`, `gen_seed`, `sup_patch`, `merge_patch` | **No se corren.** Son para convertir el Excel de Drop Coffee. Para el cliente nuevo se escribe `seed.json` directo |
| **Migraciones de Drop Coffee** | `migra_patch`, `migra3_patch`, `migra4_patch` | **No se corren.** Arreglan datos que sólo existen en Drop Coffee. El cliente nuevo arranca en `SEED_V` 1 |
| **Con datos del cliente adentro** | `operacion_patch` (diagramas y listas), `tablas_patch` (las tablas de montaje), `diagfotos_patch`, `diagoff_patch`, `png_patch`, `logo_negocio_patch`, `resultados_patch` (los alias del POS) | **Se corren con los datos del cliente nuevo.** Hay que sustituir el contenido, no la lógica |
| **Genéricos** | Los demás, incluyendo login, **recuperación de contraseña** (`clave_patch`), guardado, roles, tema, facturas, historial y los arreglos del punto 10 (`seccion_patch`, `posicion_patch`) | **Se corren tal cual** |

**Textos con el nombre del cliente adentro**, que hay que cambiar: el `<title>`, y las
cabeceras de los archivos que se exportan a Excel (menú, recetas, compras, producción,
food cost). Son siete sitios.

---

## 5. Supabase, paso a paso

El esquema ya existe. Para un cliente nuevo sólo se añaden filas.

**1. Crear el negocio.** SQL Editor:

```sql
insert into negocios (nombre) values ('Nombre del Cliente');
```

**2. Crear los usuarios.** Authentication → Users → Add user → Create new user.
**Hay que marcar "Auto Confirm User"**, si no la cuenta nace sin confirmar y no entra.

| Cuenta | Correo | Rol |
| :-- | :-- | :-- |
| Consultor | `deliani@foodbrandingpr.com` | `consultor` |
| Cliente | el correo del dueño | `cliente` |
| Empleado | el del dueño con `+cocina` antes del `@` | `empleado` |

Lo del `+cocina` es a propósito: el correo es real, es válido, y si hay que recuperar
la contraseña el enlace le llega al dueño, que es quien debe tenerla.

**3. Conectar cada usuario al negocio:**

```sql
insert into miembros (negocio_id, user_id, rol)
select n.id, u.id, 'cliente'          -- o 'consultor' / 'empleado'
from negocios n, auth.users u
where n.nombre = 'Nombre del Cliente'
  and u.email  = 'correo@delcliente.com';
```

**La columna se llama `user_id`, no `usuario_id`.** Y el `check` de la tabla tiene que
aceptar los tres roles. Si da error, es porque falta esto:

```sql
alter table public.miembros drop constraint if exists miembros_rol_check;
alter table public.miembros add constraint miembros_rol_check
  check (rol in ('cliente','consultor','empleado'));
```

**4. Verificar:**

```sql
select u.email, m.rol from miembros m join auth.users u on u.id = m.user_id;
```

**5. Permitir la dirección de regreso.** Authentication → URL Configuration.
La dirección de la plataforma del cliente tiene que estar en **Site URL** y en
**Redirect URLs**, por ejemplo `https://www.foodbrandingpr.com/app/nombre-cliente`.
Si no está, la recuperación de contraseña manda el correo pero el enlace rebota.
Añadir las dos variantes, con `www` y sin `www`, si el sitio responde por las dos.

**6. El correo de salida.** Esto hay que decidirlo por cliente.

El correo que manda Supabase por defecto **es para desarrollo, no para producción**:
tiene un límite de unos pocos envíos por hora para todo el proyecto, compartido entre
todos los clientes, y sale de un remitente de Supabase que suele caer en spam.

Mientras no se conecte un SMTP propio en Authentication → Emails → SMTP Settings,
la recuperación de contraseña funciona pero es frágil, y **el límite lo comparten
todos los clientes del proyecto**. Con un cliente se aguanta; con tres, no.

---

## 6. Trampas que ya nos costaron tiempo

Vale la pena leerlas antes, no después.

1. **El costeo vive en la base de datos, no en el HTML.** Después del primer login, los
   datos del archivo ya no se usan. Corregir el `seed.json` y volver a subir el archivo
   **no arregla lo que el cliente ya tiene guardado**. Para eso hay que subir `SEED_V`
   y escribir una migración en `migrar(d)`, que sea idempotente.
2. **El rol hay que leerlo del usuario que entró.** La política de `miembros` deja ver a
   todos los miembros del negocio, así que agarrar la primera fila devuelve el rol
   equivocado. La consulta tiene que filtrar por `user_id`.
3. **Esconder pestañas limpia la pantalla, no protege el dato.** El empleado todavía
   recibe el costeo completo. Para que no lo reciba hay que separarlo en la base de datos.
   Decírselo al cliente con esas palabras.
4. **Zona horaria.** Puerto Rico, `America/Puerto_Rico`. Las fechas de Supabase vienen
   sin zona y hay que tratarlas como UTC antes de formatear.
5. **Un mismo artículo comprado a varios precios se costea con el más alto.** Costear
   por lo alto nunca sorprende a fin de mes.
6. **Rendimientos de preparaciones.** Si falta uno, se pregunta. En Drop Coffee un
   rendimiento equivocado hacía ver el matcha casi gratis.
7. **Merma de cocción.** Lo que se rostiza o se cocina pierde peso. Costear el crudo
   como si fuera el terminado deja el plato por debajo.
8. **Español de Puerto Rico.** "Montar", no "armar". "Sleeve", no "manga". "Cajón
   monedero", no "gaveta". "Artículo", no "producto", cuando se habla del inventario.
9. **Nunca un guion largo** en ningún texto. Regla de marca.
10. **El `#` de la dirección lo usan dos cosas.** La sección que se recuerda
    (`#costeo/productos`) y el enlace de recuperación de contraseña, que llega con el
    token ahí. Mientras se está recuperando, la sección no puede escribir nada en la
    dirección o borra el token. Ya está resuelto, pero si se toca una de las dos hay
    que acordarse de la otra.

---

## 7. Verificación antes de entregar

**Las tres cuentas, siempre.** Esta regla no se salta.

| Cuenta | Qué debe ver |
| :-- | :-- |
| Consultor | Todo |
| Cliente | Todo |
| **Empleado** | **Sólo Operación.** Sin Menú, sin Costeo, sin Resultados, sin Historial y sin botón de Salir |

Probar la de empleado **en ventana privada**, y con la dirección apuntando a propósito a
una sección que no le toca, para confirmar que el rol le gana al enlace.

**Además:**

- Cuadrar el costo de 3 o 4 productos **a mano** contra la plataforma, antes de enseñarla.
- Confirmar que no quedan líneas sin costear por falta de equivalencia.
- Subir el reporte de ventas y revisar los emparejamientos dudosos.
- Si hay diagramas, abrir uno en una tablet de verdad.
- **Probar la recuperación de contraseña de punta a punta**, con un correo real:
  pedir el enlace, recibirlo, escribir la clave nueva y entrar con ella. Es la prueba
  que más se olvida y la que el cliente va a necesitar justo cuando no estés disponible.

---

## 8. Qué se le entrega al cliente

1. La dirección, su usuario y su contraseña, y los del empleado.
2. Cómo montar la tablet: entrar una vez, **Añadir a pantalla de inicio**, y que el
   equipo no borre datos de sitios al cerrar. Así la clave se escribe una sola vez.
3. Los hallazgos del costeo. **Esto es el valor real del trabajo**, más que la
   herramienta: precios de compra repetidos a distintos valores, rendimientos malos,
   productos que se venden y no están costeados, merma que nadie estaba contando.
4. Si va a recibir avisos de las listas completadas, su propia llave de **Web3Forms**.
   Es gratis y toma dos minutos.

---

## 9. Lo que todavía está pendiente en la plataforma

Para no prometerlo como si existiera:

- **El IVU por ingrediente.** Especificado en `claude/Regla-IVU-Costeo-Plataforma.md`,
  sin implementar.
- **La separación de costos en la base de datos** para la cuenta de empleado.
- **Los 37 puntos de Roy**, en `claude/Feedback-Roy-Plataforma-Costeo.md`. El punto 10
  (volver a la misma sección) ya está hecho.

**Lo que sí está listo y se hereda tal cual:** entrada con correo y contraseña,
**recuperación de contraseña desde la pantalla de entrada**, los tres roles, tema claro
y oscuro, lector de facturas en PDF y foto, listas con historial y aviso por correo,
diagramas de montaje, y food cost real contra teórico desde el reporte del POS.
