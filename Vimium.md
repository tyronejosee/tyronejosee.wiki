# 📘 Vimium - Comandos más usados

## 🧭 Navegación por enlaces

| Comando | Acción |
|--------|--------|
| `f`    | Muestra todos los enlaces en pantalla para abrirlos en la misma pestaña |
| `F`    | Muestra todos los enlaces para abrirlos en una nueva pestaña |
| `gf`   | Abre el enlace que apunta a una imagen o archivo como texto |
| `;o`   | Abrir URL o buscar con autocompletado |
| `;O`   | Igual que `;o`, pero en nueva pestaña |

---

## 🔍 Búsqueda

| Comando | Acción |
|--------|--------|
| `/`    | Buscar texto en la página |
| `n`    | Ir al siguiente resultado |
| `N`    | Ir al resultado anterior |

---

## 📜 Desplazamiento por página

| Comando | Acción |
|--------|--------|
| `j`    | Bajar |
| `k`    | Subir |
| `h`    | Izquierda |
| `l`    | Derecha |
| `d`    | Media página abajo |
| `u`    | Media página arriba |
| `gg`   | Ir al inicio de la página |
| `G`    | Ir al final de la página |
| `r`    | Recargar página |
| `yy`   | Copiar la URL actual |
| `p`    | Abrir URL desde el portapapeles |
| `P`    | Abrir en nueva pestaña desde portapapeles |

---

## 🗂️ Manejo de pestañas

| Comando | Acción |
|--------|--------|
| `J`    | Ir a la pestaña de la izquierda |
| `K`    | Ir a la pestaña de la derecha |
| `g0`   | Ir a la primera pestaña |
| `g$`   | Ir a la última pestaña |
| `t`    | Abrir una nueva pestaña con autocompletado |
| `T`    | Cambiar a pestaña con nombre (autocompletado) |
| `x`    | Cerrar pestaña actual |
| `X`    | Reabrir última pestaña cerrada |

---

## 📚 Historial y navegación

| Comando | Acción |
|--------|--------|
| `H`    | Atrás en el historial |
| `L`    | Adelante en el historial |

---

## 🔖 Marcadores

| Comando | Acción |
|--------|--------|
| `m[a-zA-Z]` | Marcar posición actual con una letra |
| `'[a-zA-Z]` | Ir a un marcador previamente guardado |
| `B`    | Abrir marcador (con autocompletado) |

---

## ⚙️ Otros útiles

| Comando | Acción |
|--------|--------|
| `gi`   | Ir al siguiente campo de entrada |
| `v`    | Entrar en "modo enfoque" para escribir en campos |
| `i`    | Entrar en "modo inserción" (ignora comandos de Vimium) |
| `Esc`  | Salir del modo inserción o enfoque |
| `?`    | Mostrar ayuda de Vimium (overlay con todos los comandos) |

---

## 🧩 Comandos especiales de configuración

Estos se definen en las **Opciones** de Vimium:

- `map`: Asigna un atajo personalizado (ejemplo: `map <c-d> scrollPageDown`)
- `unmap`: Elimina un atajo existente
- `mapkey`: Igual que `map`, pero con nombre de función
- `set`: Cambia configuraciones (ejemplo: `set smoothScroll true`)
