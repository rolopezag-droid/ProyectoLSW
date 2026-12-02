# Proyecto LSW

Aplicación web para investigar acciones y opciones, analizar datos de mercado y construir estrategias verticales. El proyecto está organizado como un monorepo de Node.js: la interfaz se comunica con APIs Express separadas para datos, cálculos y persistencia.

## Funciones principales

- Análisis de mercado con precios, velas, indicadores y noticias.
- Investigación fundamental y financiera, con datos de FMP cuando está configurado.
- Evaluación cuantitativa de opciones y estrategias verticales (Bull/Bear Call/Put).
- Registro y consulta de spreads y bitácora de investigación mediante Supabase.
- Catálogos y modelos de estrategia con MongoDB.
- Interpretación opcional de resultados mediante OpenRouter.
- Integración con Alpaca para datos de mercado y funciones de broker.

Los proveedores externos pueden requerir credenciales, permisos o planes de datos propios. La interpretación de IA es orientativa y no altera los cálculos de estrategia.

## Requisitos

- Node.js compatible con las dependencias del proyecto y npm.
- Credenciales de Alpaca para iniciar Quant Service.
- Supabase para autenticación y persistencia de spreads.
- MongoDB para las funciones de catálogos y estrategias que lo utilizan.
- Claves de FMP y OpenRouter solo si se desean usar esas integraciones.

## Inicio local

Desde la raíz del repositorio:

```bash
npm ci
```

Crea un archivo `.env` en la raíz. Como mínimo, configura Alpaca y Supabase:

```dotenv
ALPACA_API_KEY_ID=
ALPACA_API_SECRET_KEY=
ALPACA_TRADING_BASE_URL=https://paper-api.alpaca.markets
ALPACA_STOCKS_FEED=iex
ALPACA_OPTIONS_FEED=indicative

SUPABASE_URL=
SUPABASE_ANON_KEY=
```

Para usar catálogos y estrategias basados en MongoDB, agrega:

```dotenv
MONGODB_URI=
MONGODB_DATABASE=
```

Integraciones opcionales:

```dotenv
FMP_API_KEY=
OPENROUTER_API_KEY=
OPENROUTER_MODEL=
```

No guardes claves reales en el repositorio ni en archivos servidos al navegador. La configuración de OpenRouter se explica en [services/gui-service/OPENROUTER.md](services/gui-service/OPENROUTER.md). Para las tablas de Supabase y datos iniciales de MongoDB, consulta [scripts/modelo-dos-bd.md](scripts/modelo-dos-bd.md).

Inicia la aplicación con:

```bash
npm start
```

La GUI queda disponible en `http://localhost:3005`. Desde su panel puedes iniciar y administrar los servicios locales; también puedes ejecutar cada uno por separado en terminales distintas con los scripts `dev:*` de abajo.

## Servicios y comandos

| Servicio | Puerto local predeterminado | Desarrollo | Inicio |
|---|---:|---|---|
| GUI | 3005 | `npm run dev:gui` | `npm run start:gui` |
| API Gateway | 3000 | `npm run dev:gateway` | `npm run start:gateway` |
| Catálogos | 3001 | `npm run dev:catalog` | `npm run start:catalog` |
| Quant | 3002 | `npm run dev:quant` | `npm run start:quant` |
| Estrategias | 3003 | `npm run dev:strategy` | `npm run start:strategy` |
| Spreads | 3004 | `npm run dev:spread` | `npm run start:spread` |

El Gateway expone las APIs versionadas bajo `/api/v1`. Cada servicio ofrece un endpoint `/health`.

## Pruebas

Ejecuta la suite disponible con:

```bash
npm test
```

Hay también comandos específicos para Strategy y Spread, además de `npm run test:startup` para la comprobación de arranque.

## Despliegue

La configuración de Vercel está en `vercel.json`. Los secretos y URLs de servicios se configuran en el entorno del proyecto; Vercel administra las instancias, por lo que el control local de procesos no está disponible allí. Consulta [docs/despliegue-vercel.md](docs/despliegue-vercel.md) para el procedimiento, dependencias externas y limitaciones conocidas.

## Documentación

- [Tutorial para construir y entender el proyecto](docs/tutorial-construir-proyecto.md)
- [Tutorial de APIs](docs/tutorial-construir-apis.md)
- [Guía de despliegue en Vercel](docs/despliegue-vercel.md)
- [Modelo de MongoDB y Supabase](scripts/modelo-dos-bd.md)
- [Guía de OpenRouter](services/gui-service/OPENROUTER.md)
- [Verificación funcional y técnica](docs/verificacion/)

