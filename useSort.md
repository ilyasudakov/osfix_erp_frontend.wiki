# useSort

## Использование

`import { useSort } from 'Utils/hooks';`

## Принимаемые параметры:

- `<array> data` - массив данных

## Возвращаемые параметры:

- `<React.Component> table` - компонент Table с переданными столбцами, данными и прочими опциями в useTable

  Пример:

  ```javascript
  const [table] = useTable({
    data,
    isLoading,
    onClick: (item) => onSelect(item),
    columns: columns,
    actions: actions,
    nestedTable: {
      isLoading,
      columns: nestedColumns,
      actions: actionsNested,
      fieldName: "employees",
    },
    options: { fullSize: true },
  });

  return <div>{table}</div>;
  ```

## Пример использования:

```javascript

```
