# CRM modular p4p

Área/Categoría: Proyecto comercial en desarrollo | Periodo: 2026 | Estado: En desarrollo

**p4p (Pixel for Pixel)** es una plataforma SaaS modular para negocios que reúne CRM, captación de contactos, envíos de correo, mensajería (WhatsApp, chat web y bots por flujos), automatizaciones, eventos, medición de canales y herramientas para locales físicos (fidelización por QR, tarjetas para Apple/Google Wallet y reseñas). Cada negocio activa únicamente los módulos que necesita.

**Problema que resuelve:** evita que un negocio pequeño o mediano tenga que mantener listas dispersas en hojas de cálculo y herramientas desconectadas para captar clientes, enviar correos, responder mensajes, organizar eventos y gestionar programas de fidelización con control explícito de permisos por canal.

**Qué hice en el proyecto:** diseño de la arquitectura modular en monorepo (API, worker de colas y aplicación web), implementación de los módulos de negocio y contratos internos, diseño de pantallas y prototipos, integración de envíos, mensajería, fidelización y medición, además de pruebas unitarias, de integración y E2E.

> **Repositorio de presentación:** el código fuente es privado. Aquí se describe el alcance del sistema, sus módulos, la arquitectura y capturas tomadas con un negocio ficticio de prueba («Agencia Demo»).

## Equipo de trabajo

- [Jeremy Llerena](https://github.com/AlexGamerylo)

## Capturas / Demo

> Capturas del entorno de prueba (diciembre de 2026) con negocios ficticios («Agencia Demo», «Heladería La Esquina») y contactos de ejemplo.

![Inicio con las aplicaciones del sistema](docs/screenshots/main.png)

![Portada del sitio público](docs/screenshots/02-sitio-publico.png)

![Bandeja de mensajes de WhatsApp, Instagram y web](docs/screenshots/03-mensajes.png)

![Resultados de un envío de correos](docs/screenshots/04-resultados-correos.png)

![Medición: de dónde llegan los clientes](docs/screenshots/05-medicion-origen.png)

![Pantalla de caja del local](docs/screenshots/06-caja-del-local.png)

## Módulos y funcionalidad

- [x] **Núcleo de plataforma y personas:** multi-negocio, roles y permisos, ficha unificada de clientes, etiquetas, grupos dinámicos y fijos, detección de duplicados, papelera recuperable (30 días) e importación de CSV con validación previa
- [x] **Captación:** editor visual de formularios con vista previa en vivo, publicación por enlace, código QR descargable (PNG/SVG) e incrustación en sitios externos
- [x] **Envíos de correo:** editor de plantillas con variables dinámicas, vista previa en escritorio y teléfono, envíos segmentados por grupo y control de permisos de promoción
- [x] **Mensajes y bots:** bandeja compartida de conversaciones, chat web incrustable, plantillas de WhatsApp y bots de bienvenida con registro
- [x] **Mensajes automáticos:** recetas listas para activar (como bienvenida) y flujos configurables con horarios y topes de envío
- [x] **Eventos:** creación y publicación de eventos presenciales o en línea con cupos, inscripciones, recordatorios y control de asistencia
- [x] **Medición:** atribución por canal de llegada, recorridos paso a paso (embudo), resultados de envíos y enlaces con origen
- [x] **Módulos para locales físicos:** gestión de sedes, programa de sellos y premios por QR, tarjetas digitales (Apple Wallet y Google Wallet), avisos y reseñas
- [x] **Facturación y operación:** consola del operador, planes modulares y facturación electrónica en evolución

## Tecnologías

`TypeScript` | `Node.js` | `NestJS` | `Fastify` | `Next.js` | `React` | `Tailwind CSS` | `PostgreSQL` | `Drizzle ORM` | `pg-boss` | `Better Auth` | `oRPC` | `Zod` | `Docker` | `Vitest` | `Playwright`

## Ejecución

Código privado: no se puede ejecutar.

## Métricas de Progreso

| Indicador | Valor |
| :--- | :--- |
| Commits totales | 4 |
| Issues/PRs fusionados | 1/1 issues · 1/1 PRs |
| Módulos de negocio | 24 |
| Versión desplegada de referencia | v0.12.0 |
| Pruebas automatizadas | Batería unitaria, de integración y E2E (Vitest + Playwright) |
| Última actualización | 2026-12-16 |

## Retrospectiva y Aprendizajes

- **Habilidades desarrolladas:** arquitectura de un monorepo modular en TypeScript, modelado de datos multi-tenant en PostgreSQL, colas de trabajo asíncronas, autenticación con Better Auth, diseño de interfaces claras para usuarios no técnicos y pruebas E2E a gran escala.
- **Qué funcionó bien:** definir contratos claros por módulo con validación de fronteras entre paquetes, validar pantallas con prototipos antes de programarlas y separar el procesamiento en segundo plano mediante un worker con `pg-boss`.
- **Qué se podría mejorar:** estabilizar pruebas de capturas de referencia dependientes del orden de datos en E2E y completar las integraciones externas sujetas a revisión de terceros (publicación en Google Wallet y permisos de Meta).
- **Conceptos técnicos clave aplicados:** arquitectura modular con límites verificados, multi-tenancy, contratos tipados de extremo a extremo (oRPC + Zod), colas transaccionales en PostgreSQL y control granular de consentimientos.
