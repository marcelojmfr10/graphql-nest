# 02-todo

API GraphQL de tareas (code-first) en memoria.

## Stack

- NestJS 11.0.1
- TypeScript 5.7.3
- RxJS 7.8.1
- GraphQL 16.11.0
- Apollo Server 4.12.2
- Jest 29.7.0

## Arquitectura

- Apollo driver; esquema generado desde decoradores.

### Estructura

| Ruta | Contenido |
|---|---|
| `src/todo/` | Resolver, service, entity, inputs, args, types |
| `src/hello-world/` | Ejemplo básico |
| `src/schema.gql` | Esquema generado |

## Puesta en marcha

```bash
yarn install
yarn start:dev
```

### Variables de entorno

Usadas por el código:

- `PORT`

## Scripts

| Comando | Ejecuta |
|---|---|
| `yarn build` | `nest build` |
| `yarn format` | `prettier --write "src/**/*.ts" "test/**/*.ts"` |
| `yarn start` | `nest start` |
| `yarn start:dev` | `nest start --watch` |
| `yarn start:debug` | `nest start --debug --watch` |
| `yarn start:prod` | `node dist/main` |
| `yarn lint` | `eslint "{src,apps,libs,test}/**/*.ts" --fix` |
| `yarn test` | `jest` |
| `yarn test:watch` | `jest --watch` |
| `yarn test:cov` | `jest --coverage` |
| `yarn test:debug` | `node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand` |
| `yarn test:e2e` | `jest --config ./test/jest-e2e.json` |

## Notas

- Playground en `http://localhost:3000/graphql` (Apollo Sandbox).
