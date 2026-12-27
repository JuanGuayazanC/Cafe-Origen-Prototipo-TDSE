# Prototipo Café Origen: cambios de pedido a productores

> ⚠️ Estado: ***FINALIZADO*** Versión académica

Prototipo del Café Origen: gestión de cambios de pedido entre compradores y productores de café.

## El problema

Cuando compras necesita cambiar un pedido ya hecho a un productor de café (el producto, la cantidad o la fecha de entrega), el cambio tiene que llegarle al productor y él tiene que responder antes de que el pedido cambie. Si el cambio llega tarde, se repite o no se sabe quién decide, el productor puede entregar algo distinto de lo que se necesita.

## La propuesta

Una API que registra cada cambio de pedido, lo marca como urgente si corresponde y recoge la respuesta del productor. El pedido solo cambia si el productor acepta. No usa IA: todo sale de reglas. Corresponde a la variación C del proyecto: productores.

- Marca como urgente un cambio a menos de 48 horas de la entrega y le da al productor 12 horas para responder; si no es urgente, 2 días hábiles.
- El productor puede aceptar, rechazar o pedir revisión; si pide revisión, compras la resuelve.
- Sin respuesta, se mantiene el pedido anterior.
- Máximo 2 cambios por pedido.
- Un reintento con la misma `Idempotency-Key` no crea un cambio nuevo.

No hace: enviar mensajes reales (el medio solo se informa), integrarse con el ERP, autenticar usuarios ni guardar datos al apagarse.

## Arquitectura

```mermaid
flowchart LR
    Cliente["Compras o productor<br/>(demo.py, curl)"] -->|HTTP JSON| Servidor["cafe/servidor.py<br/>API HTTP"]
    Servidor --> Reglas["cafe/reglas.py<br/>reglas R1 a R9"]
    Reglas --> Datos[("Memoria<br/>cargada de datos/pedidos.json")]
```

Una sola aplicación en capas: el servidor recibe y valida las solicitudes, y las reglas deciden.

**Decisiones clave:**
- **Solo reglas, sin IA:** cada respuesta dice qué reglas se aplicaron (`reglas_aplicadas`) y por qué (`explicacion`).
- **Solo la biblioteca estándar de Python** (`http.server`, `json`, `unittest`): no hay nada que instalar.
- **Reloj fijable con `--ahora`:** la demostración y las pruebas dan siempre el mismo resultado con los datos ficticios.

## Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## Estructura del proyecto

```
📦 Cafe-Origen-Prototipo-TDSE
 ┣ 📂 cafe/
 ┃ ┣ 📜 __init__.py            # Paquete de la aplicación
 ┃ ┣ 📜 reglas.py              # Reglas de negocio R1 a R9 y gestor de cambios
 ┃ ┗ 📜 servidor.py            # API HTTP, validación de entradas y registro
 ┣ 📂 datos/
 ┃ ┗ 📊 pedidos.json           # Tres pedidos ficticios para el piloto
 ┣ 📂 pruebas/
 ┃ ┣ 📜 __init__.py            # Paquete de pruebas
 ┃ ┗ 📜 test_api.py            # 11 pruebas de la API
 ┣ 📜 demo.py                  # Demostración: caso válido, inválido y conflicto
 ┣ ⚙️ .gitignore               # Excluye la caché de Python
 ┗ 📄 README.md                # Este archivo
```

## Requisitos

- Python 3.10 o superior, sin librerías externas. Probado con Python 3.14 en Windows 11.

## Ejecución

Desde la carpeta del repositorio:

```bash
git clone https://github.com/JuanGuayazanC/Cafe-Origen-Prototipo-TDSE.git
cd Cafe-Origen-Prototipo-TDSE
python -m cafe.servidor --ahora 2026-11-26T09:00
```

El servidor escucha en `http://127.0.0.1:8000`; `--puerto` cambia el puerto. `--ahora` fija el reloj para que los resultados se repitan con los datos ficticios; sin esa opción se usa la hora del equipo.

En otra terminal, la demostración:

```bash
python demo.py valido
python demo.py invalido
python demo.py conflicto
```

> [!NOTE]
> El estado se reinicia al apagar el servidor. Reinícialo antes de repetir la demostración.

## Cómo se usa

| Método y ruta | Entrada | Éxito | Errores |
| --- | --- | --- | --- |
| `GET /salud` | Nada | 200 | |
| `GET /pedidos/{id}` | Nada | 200: pedido y sus cambios | 404 |
| `GET /cambios/{id}` | Nada | 200: estado del cambio | 404 |
| `POST /cambios` | `pedido_id`, `producto`, `cantidad`, `fecha_entrega` (AAAA-MM-DDTHH:MM), `motivo`. Encabezado opcional `Idempotency-Key` | 201 | 400, 404, 409 |
| `POST /cambios/{id}/respuesta` | `decision`: `aceptar`, `rechazar` o `pedir_revision`; `comentario` opcional | 200 | 400, 404, 409 |
| `POST /cambios/{id}/resolucion` | `responsable`, `nota` (cierra una revisión sin cambiar el pedido) | 200 | 400, 404, 409 |

Ejemplo: registrar un cambio (`python demo.py valido`).

```json
{
  "pedido_id": "PED-001",
  "producto": "Café pergamino",
  "cantidad": 450,
  "fecha_entrega": "2026-12-10T08:00",
  "motivo": "Ajuste de demanda"
}
```

Respuesta `201` (resumida):

```json
{
  "solicitud_id": "…",
  "cambio": {
    "id": "CAM-…",
    "pedido_id": "PED-001",
    "numero": 1,
    "estado": "pendiente_respuesta",
    "urgente": false,
    "canal": "correo",
    "creado": "2026-11-26T09:00",
    "responder_antes_de": "2026-11-30T09:00"
  }
}
```

Un error trae el código, el mensaje y la regla. Por ejemplo, el tercer cambio de un pedido (`python demo.py conflicto`) recibe `409`:

```json
{
  "solicitud_id": "…",
  "error": {
    "codigo": "limite_de_cambios",
    "mensaje": "El pedido PED-003 ya tuvo 2 cambios. No se permiten más.",
    "regla": "R7"
  }
}
```

Toda respuesta trae `solicitud_id`, también en el encabezado `X-Solicitud-Id`. El registro en consola anota por solicitud el identificador, el método, la ruta, el estado, el código de error y la duración en milisegundos.

### Fallas y reintentos

- Si se pierde la respuesta, se reintenta `POST /cambios` con la misma `Idempotency-Key`: no se crea ni se cuenta otro cambio.
- Responder un cambio vencido, reemplazado o ya respondido devuelve 409 sin modificar el pedido.
- Un error inesperado devuelve 500 sin detalles internos; el detalle queda en el registro.

### Reglas

| Regla | Contenido | Origen |
| --- | --- | --- |
| R1 | Notificación inmediata por el mismo medio del pedido | Estudiante |
| R2 | Menos de 48 horas: urgente y decide el productor | Propuesta de la IA, aprobada |
| R3 | Plazo de 2 días hábiles; 12 horas si es urgente | 2 días: estudiante. 12 horas: IA, aprobada |
| R4 | Sin respuesta, sigue el pedido anterior | Estudiante |
| R5 | Aceptar, rechazar o pedir revisión | Aceptar y rechazar: estudiante. Revisión: variación C |
| R6 | En revisión no hay cambio hasta que compras resuelva | Estado: estudiante. Quién resuelve: IA, aprobada |
| R7 | Máximo 2 cambios por pedido | Límite: estudiante. Cifra: IA, aprobada |
| R8 | Un cambio nuevo reemplaza al pendiente | IA al programar, por revisar |
| R9 | Idempotencia ante reintentos | IA al programar, por revisar |

Supuestos añadidos al programar, por revisar:

- Las 48 horas se miden contra la entrega más cercana entre la actual y la propuesta.
- El plazo de respuesta nunca pasa de la fecha de entrega.
- Los días hábiles son de lunes a viernes, sin festivos.
- Compras cierra una revisión sin cambiar el pedido; si hace falta, propone un cambio nuevo, que cuenta para el límite.

Las cifras 48, 2 y 12 y el límite de cambios son supuestos del piloto, no datos del expediente.

### Datos ficticios

`datos/pedidos.json` contiene tres pedidos inventados: PED-001 (con tiempo), PED-002 (urgente con el reloj de la demostración) y PED-003 (para el límite). No representan datos de la empresa.

## Pruebas

```bash
python -m unittest -v
```

Resultado esperado: `Ran 11 tests` y `OK`. Las pruebas levantan su propio servidor; no hace falta tener otro corriendo.

| Prueba | Qué comprueba |
|---|---|
| `test_1_caso_valido` | 201, pendiente de respuesta, pedido sin cambiar |
| `test_2_entrada_invalida` | 400 `entrada_invalida`, sin crear cambios |
| `test_3_conflicto_limite_de_cambios` | El tercer cambio recibe 409 `limite_de_cambios` |
| `test_urgente_tiene_12_horas` | Un cambio urgente tiene 12 horas para responder |
| `test_aceptar_actualiza_el_pedido` | Aceptar cambia el pedido |
| `test_rechazar_conserva_el_pedido` | Rechazar deja el pedido como estaba |
| `test_sin_respuesta_conserva_el_pedido` | Sin respuesta, sigue el pedido anterior |
| `test_revision_bloquea_hasta_que_compras_resuelve` | En revisión no hay cambio hasta que compras resuelve |
| `test_cambio_reemplazado_no_se_puede_aceptar` | Un cambio reemplazado ya no se puede aceptar |
| `test_reintento_no_duplica` | Un reintento con la misma clave no crea otro cambio |
| `test_pedido_inexistente` | Un pedido que no existe devuelve 404 |

## Despliegue

No está desplegado: el servidor solo escucha en `127.0.0.1`.

> [!NOTE]
> Diseño propuesto por la IA para la nube, por revisar y sin implementar:
>
> | Pieza | Función |
> | --- | --- |
> | Puerta de enlace con HTTPS y autenticación | Identifica a compras y a cada productor, y limita solicitudes |
> | La API en un contenedor administrado | Aplica las reglas |
> | Base de datos relacional | Guarda pedidos, cambios, respuestas y claves de idempotencia, con copias de seguridad |
> | Cola con reintentos | Envía la notificación por el medio del pedido sin perderla si el medio falla |
> | Registros y alertas | Seguimiento por `solicitud_id`; aviso ante errores y plazos vencidos |

## Problemas comunes

| Síntoma | Solución |
|---|---|
| `No hay servidor. Ejecute primero: python -m cafe.servidor …` | Arranca el servidor en otra terminal antes de `demo.py`. |
| Al repetir la demostración salen 409 que antes no salían | El estado sigue en memoria: apaga el servidor (Ctrl+C) y vuelve a arrancarlo. |
| El puerto 8000 está ocupado | Arranca con `--puerto 8001` y corre la demo con `CAFE_URL=http://127.0.0.1:8001`. |

## Estado y limitaciones conocidas

| Limitación | Por qué importa | Cómo se resolvería |
|---|---|---|
| Sin autenticación | Cualquiera con acceso a la máquina podría responder por un productor | La puerta de enlace con autenticación del diseño de despliegue |
| Sin persistencia | Todo se pierde al apagar el servidor | Una base de datos relacional |
| Sin envío real de notificaciones | El medio del pedido solo se informa | Una cola con reintentos hacia el correo u otro medio |

## Uso de IA

El código, las pruebas y la primera versión de este README se generaron con Claude Code (Claude Sonnet 5.5) a partir de las reglas definidas y aprobadas por el estudiante. El estudiante ejecutó las pruebas y las demostraciones en su equipo el 2026-11-26 y funcionaron.

## Autor

CÉSAR RENÉ BELTRÁN SOTELO  
* [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC)  

Transformación Digital y Soluciones Empresariales (TDSE-2 LEC y TDSE-201 LAB)  
Decanatura de Ingeniería de Sistemas (ISIS) → Centro de Estudios en Gestión y Arquitectura de Datos, Tecnología y Ciberseguridad  
Ingeniería de Sistemas  
Escuela Colombiana de Ingeniería Julio Garavito  
2026-2  

## Estadísticas del repositorio

![Tamaño del código](https://img.shields.io/github/languages/code-size/JuanGuayazanC/Cafe-Origen-Prototipo-TDSE?style=flat-square&label=tama%C3%B1o%20del%20c%C3%B3digo)
