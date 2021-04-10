# useSort

## Использование

`import { useSort } from 'Utils/hooks';`

## Принимаемые параметры:

- `<array> data` - массив данных

- `<object> props` - опции для useSort

- `<array> changableParams` - массив зависимых переменных при изменении которых, useSort запустит сортировку заново.

## Возвращаемые параметры:

- `<array> sortedData` - отсортированный изначальный массив данных

- `<object> sortOrder` - объект хранящий данные о текущем сортируемом поле

  Пример:

  ```javascript
  {
    curSort: 'date',
    date: 'desc', // desc | asc
  }
  ```

- `<DOMElement> sortPanel` - DOM элемент с HTML Select элементом для выбора текущей сортировки.

  Пример:

  ```javascript
  {
    curSort: 'date',
    date: 'desc', // desc | asc
  }
  ```

## Пример использования:

```javascript
const { sortPanel, sortedData } = useSort(
  data,
  {
    ignoreURL: false,
    sortOrder: {
      curSort: "date",
      date: "asc",
    },
    sortOptions: [
      { value: "date asc", text: "По дате (убыв.)" },
      { value: "date desc", text: "По дате (возр.)" },
    ],
  },
  [data, curPage, searchQuery]
);
```
