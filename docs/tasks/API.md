# API — MyShelf

## Visión general
Definir y exponer la interfaz HTTP de **MyShelf** en **FastAPI**, funcionando como el puente tipado y validado entre el frontend (**Next.js**) y los servicios/datos del backend (**PostgreSQL**).

## Cómo se complementa con las demás áreas
* **Con Backend:** Las rutas en `backend/app/api/routes/` reciben la petición, validan entradas y salidas con esquemas **Pydantic** (`schemas/`) y delegan la lógica de negocio a `services/`.
* **Con DB y Datos:** Respeta las entidades (`grupos`, `usuarios`, `miembros_grupo`, `items_mandado_inventario`), el aislamiento obligatorio por `grupo_id`, los estados válidos (`pendiente`, `comprado`, `en_inventario`) y la precisión monetaria.
* **Con Frontend:** Expone contratos JSON previsibles; las rutas de ítems y análisis incluyen `grupo_id`, y las rutas de grupos aceptan `usuario_id` como filtro. Devuelve códigos HTTP claros (`400`, `404`, `422`) para que `frontend/src/services/` y `frontend/src/types/` consuman la API sin ambigüedad.
* **Con Documentación:** Se apoya en la documentación interactiva automática de FastAPI (`/docs`) y en `docs/tasks/API.md` para verificar contratos antes y durante la integración.

## Endpoints implementados

| Método | Ruta | Función |
| :--- | :--- | :--- |
| `POST` | `/usuarios` | Registrar usuario |
| `GET` | `/usuarios/{usuario_id}` | Consultar usuario |
| `GET` | `/usuarios/{usuario_id}/grupos` | Listar grupos del usuario |
| `GET` | `/grupos?usuario_id=` | Listar grupos, opcionalmente filtrados por usuario |
| `POST` | `/grupos` | Crear grupo |
| `GET`, `PATCH` | `/grupos/{grupo_id}` | Consultar o actualizar grupo |
| `POST` | `/grupos/unirse` | Unirse con código de invitación |
| `GET` | `/grupos/{grupo_id}/miembros` | Listar miembros |
| `DELETE` | `/grupos/{grupo_id}/miembros/{usuario_id}` | Salir del grupo |
| `GET`, `POST` | `/grupos/{grupo_id}/items` | Listar o crear ítems |
| `GET`, `PATCH`, `DELETE` | `/grupos/{grupo_id}/items/{item_id}` | Consultar, actualizar o eliminar ítem |
| `POST` | `/grupos/{grupo_id}/items/{item_id}/consumir` | Marcar consumo y, opcionalmente, reponer |
| `GET` | `/grupos/{grupo_id}/analisis` | Consultar resumen de gasto, compras y caducidad |

La definición interactiva de parámetros y respuestas en `/docs` es la referencia final del contrato.

## Tareas y guía de trabajo
* [ ] **Organizar rutas por recurso (`backend/app/api/routes/`):** Separar los *endpoints* en módulos claros (por ejemplo `grupos.py`, `items.py` y `analisis.py`).
* [ ] **Mantener los *endpoints* del MVP actualizados:**
  * [ ] **Grupos:** listar y crear grupos, además de unir/gestionar miembros (ej. `GET /grupos`, `POST /grupos`, unión por código de invitación).
  * [ ] **Ítems:** listar ítems filtrados por `grupo_id` (y filtros opcionales como `estado`), crear ítem (`POST`), actualizar parcialmente (`PATCH` para estado, cantidad o datos) y eliminar (`DELETE`).
  * [ ] **Análisis:** consultar resúmenes por `grupo_id` (gasto, desglose por categoría, productos más comprados y alertas de caducidad calculadas en backend).
* [ ] **Validar entradas, salidas y errores:** Usar esquemas Pydantic (`Create`, `Update`, `Out`), distinguir parámetros de ruta vs. *query params* y responder con códigos HTTP adecuados (`400`, `404`, `422`).
* [ ] **Probar en `/docs`:** Verificar cada ruta con casos válidos e inválidos en Swagger antes de darla por terminada.

## Cómo se junta al final
Las rutas quedan registradas en `backend/app/main.py` con **CORS** habilitado para el origen del frontend y validadas en `/docs`, listas para que el frontend las consuma desde `src/services/` con refresco inmediato y *polling* controlado.

---