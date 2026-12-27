# Tickets Manager

Sistema avanzado de tickets para Discord construido sobre **Componentes V2**, con soporte para múltiples paneles/sistemas independientes, departamentos personalizables, formularios, transcripciones, bloqueo de usuarios y cola automática.

## Índice

- [Requisitos / Variable necesaria](#requisitos--variable-necesaria)
- [1.0 Múltiples sistemas de tickets](#10--múltiples-sistemas-de-tickets)
- [2.0 Configuración global](#20--configuración-global)
  - [2.0.1 Categoría global](#201--categoría-global)
  - [2.0.2 Canal de logs (registros)](#202--canal-de-logs-registros)
  - [2.0.3 Nombre de los tickets](#203--nombre-de-los-tickets)
  - [2.1 Mensaje del panel](#21--mensaje-del-panel)
  - [2.2 Mensajes de respuestas](#22--mensajes-de-respuestas)
  - [2.3 Transcripciones](#23--transcripciones)
  - [2.4 Roles de admin](#24--roles-de-admin)
  - [2.5 Roles de staff](#25--roles-de-staff)
  - [2.6 Preferencias](#26--preferencias)
  - [2.7 Límites de tickets](#27--límites-de-tickets)
    - [2.7.1 Límite por servidor](#271--límite-por-servidor)
    - [2.7.2 Límite por usuario](#272--límite-por-usuario)
    - [2.7.3 Límite por departamento](#273--límite-por-departamento)
  - [2.8 Sistema de tickets en cola](#28--sistema-de-tickets-en-cola)
  - [2.9 Formulario global (preguntas al abrir ticket)](#29--formulario-global-preguntas-al-abrir-ticket)
  - [2.10 Bloqueo de usuarios](#210--bloqueo-de-usuarios)
    - [2.10.1 Bloquear usuario](#2101--bloquear-usuario)
    - [2.10.2 Desbloquear usuario](#2102--desbloquear-usuario)
- [3.0 Múltiples departamentos](#30--múltiples-departamentos)
  - [3.1 Configuración de departamentos](#31--configuración-de-departamentos)
  - [3.2 Estilo del departamento](#32--estilo-del-departamento)
  - [3.3 Categoría personalizada para este departamento](#33--categoría-personalizada-para-este-departamento)
  - [3.4 Canal de logs (registros) para este departamento](#34--canal-de-logs-registros-para-este-departamento)
  - [3.5 Mensaje de bienvenida](#35--mensaje-de-bienvenida)
  - [3.6 Roles permitidos](#36--roles-permitidos)
  - [3.7 Formulario por departamento](#37--formulario-por-departamento)
- [4.0 Etiquetas (placeholders)](#40--etiquetas-placeholders)
  - [4.1 Etiquetas generales](#41--etiquetas-generales)
  - [4.2 Etiquetas en el nombre de los tickets](#42--etiquetas-en-el-nombre-de-los-tickets)
  - [4.3 Etiquetas de formulario](#43--etiquetas-de-formulario)
- [5.0 Importante](#50--importante)
- [6.0 Soporte](#60--soporte)
- [7.0 Créditos](#70--créditos)

---

## ⚙️ Requisitos / Variable necesaria

Para poner en marcha todo el sistema únicamente necesitas crear **una variable** en BDFD:

| Nombre | Valor inicial |
| :--- | :--- |
| `ticketsManagerBytico.oficial` | *(vacío)* |

El sistema se encarga automáticamente de todo lo demás 😉.

### Comandos principales

| Comando | Descripción |
| :--- | :--- |
| `<prefixDeTuBot>ticket-config` | Abre el menú principal para empezar a configurar los sistemas de tickets |
| `<prefixDeTuBot>ticket-panel` | Activa / publica el panel de tickets |
| `<prefixDeTuBot>ticket-stats` | Muestra las estadísticas de atención de tickets del sistema |
| `<prefixDeTuBot>ticket-staff` | Muestra las estadísticas de atención de un miembro del staff |
| `<prefixDeTuBot>ticket-blocked` | Permite bloquear o desbloquear usuarios del sistema de tickets |

> **Nota:** Estos subprefijos (`ticket-config`, `ticket-panel`, `ticket-stats`, `ticket-staff` y `ticket-blocked`) se pueden editar fácilmente en el código.

---

## 1.0 📍 Múltiples sistemas de tickets

Permite crear hasta **5 sistemas (paneles) de tickets** completamente independientes dentro de un mismo servidor, cada uno con su propia configuración, staff, límites y departamentos.

## 2.0 🗃️ Configuración global

Cada sistema de tickets cuenta con ajustes generales propios que definen el comportamiento base de sus canales y flujos.

### 2.0.1 📂 Categoría global

Define la categoría donde se crearán por defecto los canales de tickets de ese sistema.

### 2.0.2 ✉️ Canal de logs (registros)

Establece el canal donde se enviará el historial de acciones del sistema: apertura, reclamación, liberación de reclamo, cierre, eliminación y valoraciones.

### 2.0.3 🪪 Nombre de los tickets

Configura la plantilla con la que se nombrarán los canales o hilos al abrir un ticket.

### 2.1 📃 Config Mensaje del panel

Define el texto o cabecera que acompaña al mensaje publicado con los departamentos al activar el panel de tickets.

### 2.2 📝 Config Mensajes de respuestas

Permite personalizar los mensajes automáticos para cada evento del ciclo de vida:

- Reclamar un ticket
- Retirar la reclamación
- Abrir un ticket
- Cerrar un ticket
- Eliminar un ticket
- Valorar la atención
- Mensaje global de bienvenida al ticket

### 2.3 📖 Config Transcripción

Activa o configura la exportación de transcripciones al cerrar/archivar un ticket. Se envían tanto al **canal de logs** configurado como por **MD (DM)** al usuario que abrió el ticket.

### 2.4 👑 Roles de admin

Configura los roles autorizados para administrar y configurar los sistemas de tickets del servidor (hasta **5 roles**).

### 2.5 👔 Config Roles de staff

Define los roles con acceso operativo a los tickets del sistema (hasta **5 roles**).

### 2.6 🔩 Config Preferencias

Ajusta las reglas generales de atención:

- Obligatoriedad de indicar un motivo al abrir un ticket
- Activación del sistema de reclamo
- Permisos sobre quiénes pueden cerrar tickets

### 2.7 📁 Config Límites de tickets

Controla la concurrencia de tickets abiertos para evitar saturación en el servidor o abusos por usuario.

#### 2.7.1 📁 Límite por servidor

Establece el máximo de tickets abiertos simultáneamente en el sistema. Al alcanzarse, no se podrán abrir nuevos canales hasta que se cierre y elimine uno —a menos que esté activo el sistema de cola, en cuyo caso el ticket queda en espera.

#### 2.7.2 📁 Límite por usuario

Limita cuántos tickets abiertos puede mantener un mismo usuario sumando todos los departamentos del sistema.

#### 2.7.3 📁 Límite por departamento

Limita cuántos tickets abiertos puede tener un usuario dentro de un mismo departamento.

### 2.8 📬 Config Sistema de tickets en cola

Almacena solicitudes cuando se llena el cupo máximo de tickets abiertos en el servidor y las abre automáticamente conforme se liberan espacios. Permite definir un máximo de hasta **30 tickets en cola**.

### 2.9 📚 Config Formulario (preguntas al abrir ticket)

Configura preguntas previas a la apertura para obtener contexto del problema antes de crear el canal.

### 2.10 🚫 Bloqueo de usuarios

Controla el acceso al sistema de tickets para evitar spam, abusos o mal uso por parte de ciertos usuarios.

#### 2.10.1 ⛔ Bloquear usuario

Permite bloquear a un usuario del sistema durante un tiempo específico (por ejemplo, en `s`, `m`, `h` o `d`) indicando el motivo. Mientras el bloqueo esté activo, el usuario no podrá abrir nuevos tickets. Ideal para moderar a quienes hagan mal uso del sistema.

#### 2.10.2 ✅ Desbloquear usuario

Permite seleccionar a un usuario actualmente bloqueado para levantarle la restricción de inmediato y que pueda volver a abrir tickets con normalidad.

## 3.0 🏷️ Múltiples departamentos

Cada sistema admite hasta **12 departamentos** (por ejemplo: *Soporte*, *Compras*, *Reportes*), cada uno con opciones propias.

### 3.1 🏷️ Configuración de departamentos

Cada departamento puede tener ajustes específicos o heredar la configuración global del sistema cuando no requiera un comportamiento distinto.

### 3.2 🔖 Config estilo del departamento

Personaliza la presentación visual del departamento en el panel: **icono**, **nombre** y **descripción**.

### 3.3 📂 Categoría personalizada para este departamento

Define una categoría específica donde se abrirán exclusivamente los canales de tickets creados en este departamento. Si no se configura, el sistema utilizará la **categoría global**.

### 3.4 ✉️ Canal de logs (registros) para este departamento

Establece un canal independiente para recibir el historial de actividad de este departamento (apertura, reclamación, cierre, eliminación y valoraciones). Si se deja sin configurar, los registros se enviarán al **canal de logs global**.

### 3.5 👋 Config Mensaje de bienvenida

Permite definir un mensaje inicial propio al abrir un ticket en ese departamento. Si no se configura, se utiliza el mensaje de bienvenida global del sistema.

### 3.6 🔧 Config Roles permitidos

Restringe la apertura del departamento únicamente a usuarios que posean al menos uno de los roles indicados (hasta **5 roles**). Ideal para soporte VIP, alianzas o áreas internas.

### 3.7 📚 Config Formulario (preguntas al abrir ticket)

Define preguntas específicas para el departamento. Si no se configuran, se toma el formulario global del sistema.

## 4.0 📌 Etiquetas (placeholders)

Etiquetas dinámicas disponibles para personalizar embeds, nombres de canales y respuestas del sistema.

### 4.1 📌 Etiquetas Generales

| Etiqueta | Descripción |
| :--- | :--- |
| `{owner_ticket.mention}` | Mención al usuario que abrió el ticket |
| `{staffRole.mention}` | Mención a los roles de staff configurados |
| `{staff.mention}` | Mención al miembro del staff que interactúa con los controles |

### 4.2 📌 Etiquetas en nombre de los tickets

| Etiqueta | Descripción |
| :--- | :--- |
| `{ticket.number}` | Número correlativo del ticket |
| `{dept.icon}` | Icono del departamento |
| `{dept.name}` | Nombre del departamento |
| `{owner_ticket.name}` | Nombre del usuario que abrió el ticket |

### 4.3 📌 Etiquetas de formulario

Permiten inyectar las preguntas y respuestas del formulario dentro del mensaje de bienvenida del ticket:

| Etiqueta | Descripción |
| :--- | :--- |
| `{question1.name}` | Texto de la pregunta 1 |
| `{question1.response}` | Respuesta a la pregunta 1 |
| `{question2.name}` | Texto de la pregunta 2 |
| `{question2.response}` | Respuesta a la pregunta 2 |
| `{question3.name}` | Texto de la pregunta 3 |
| `{question3.response}` | Respuesta a la pregunta 3 |
| `{question4.name}` | Texto de la pregunta 4 |
| `{question4.response}` | Respuesta a la pregunta 4 |
| `{question5.name}` | Texto de la pregunta 5 |
| `{question5.response}` | Respuesta a la pregunta 5 |

## 5.0 ⚠️ IMPORTANTE

Cualquier modificación realizada al código, variables, estructura o configuración interna del sistema hará que **pierdas automáticamente el derecho a recibir soporte técnico**. Si necesitas cambios o funciones extra, consúltalo antes de editar el proyecto.

## 6.0 💬 Soporte

Si necesitas ayuda con el sistema o con BDFD en general, puedes unirte a cualquiera de los siguientes servidores de Discord:

- **Servidor Oficial (TicoBDFD | Soporte):** https://discord.gg/YyAKWUXKtH
- **Servidor The BDS World (soporte para BDFD):** https://discord.gg/xxAuBcRDy6

## 7.0 🙌 Créditos

- **Desarrollador:** [Tico#](https://discord.com/users/635160512832733185)
- **API (Transcripción):** [Edgajuman (Akiomae)](https://discord.com/users/836623013641191464)
  - **Web:** [Akiomae](https://akiomae.xyz/)
- **Tester:** [TwisSpark](https://discord.com/users/990122876411727882)
  - **GitHub:** [TwisSparkGitHub](https://github.com/TwisSpark)
