# usePagination

## Использование

`import { usePagination } from 'Utils/hooks';`

## Принимаемые параметры:

- `<func> loadFunction`

- `<array> changableParams` - массив зависимых переменных при изменении которых, usePagination ререндерится.

- `<string.oneOf['static', 'dynamic']> type`

- `<object> props` - опции для usePagination

## Возвращаемые параметры:

- `<bool> isLoading`

- `<array> data`

- `<object> sortOrder`

- `<func> sortOrder`

- `<integer> curPage`

- `<func> setCurPage`

- `<integer> itemsPerPage`

- `<func> setItemsPerPage`

- `<integer> itemsCount`

- `<React.Component> pagination`

## Пример использования:

Статическая пагинация:

```javascript
const pages = usePagination(
  () => sortRequests(data.requests, sortBy),
  [data.requests],
  "static",
  {
    size: 10,
    ignoreURL: true,
  }
);
```

Динамическая пагинация:

```javascript
const {
  curPage,
  setCurPage,
  itemsPerPage,
  data,
  isLoading,
  pagination,
} = usePagination(
  () => getLogsListByType(curCategory, itemsPerPage, curPage - 1, sortOrder),
  [curCategory, sortOrder, setCurPage, curPage],
  "dynamic"
);
```
