# ESLint Rules

Конфигурация ESLint для проектов на React и TypeScript. Она проверяет JavaScript, TypeScript, JSX и JSON, сортирует импорты и подсвечивает неиспользуемые импорты.

## Подключение

Понадобятся Node.js 22.13+ из ветки 22.x или Node.js 24 и новее, а также pnpm.

В корне проекта установите конфигурацию и ESLint:

```sh
pnpm add -D github:khiskam/eslint-rules eslint@^10 @eslint/js@^10
```

Создайте `eslint.config.mjs`:

```js
export { default } from "eslint-rules";
```

Запустите проверку:

```sh
pnpm exec eslint .
```
