# Table

## Использование

`import Table from 'Components/Table/Table';`

## Принимаемые параметры:

- `<array> data` - массив данных

- `<array> columns` - массив столбцов таблицы

  Пример:

  ```javascript
  const columns = [
    {
      text: "ФИО",
      value: "lastName",
      formatFn: (item) => `${item.lastName} ${item.name} ${item.middleName}`,
    },
    {
      text: "Дата рождения",
      value: "dateOfBirth",
      formatFn: ({ dateOfBirth }) => formatDateString(dateOfBirth),
    },
    { text: "Гражданство", value: "" },
    { text: "Должность", value: "position" },
  ];
  ```

- `<func> actions` - функция для получения действий для элемента таблицы

  Пример:

  ```javascript
  const actions = (item) => [
    {
      elementType: "edit",
      title: "Редактировать запись",
      link: `/path/edit/${item.id}`,
    },
    {
      onClick: () => someFunction(item.employees, item.name),
      icon: "print",
      text: "Печать",
      isOutside: true,
    },
  ];
  ```

- `<object> loading` - объект с информацией о загрузке

  Пример:

  ```javascript
  {
    ...rest,
    loading: {
      isLoading,
      itemsPerPage: 20, //опционально
    }
  };
  ```

- `<object> nestedTable` - Объект с данными о вложенной таблице

  Пример:

  ```javascript
  {
    ...rest,
    nestedTable: {
      isLoading,
      columns: nestedColumns,
      actions: actionsNested,
      fieldName: 'employees',
    },
  };
  ```

- `<func> onClick` - функция, вызываемая при нажатии на ряд таблицы

  Пример:

  ```javascript
  {
    ...rest,
    onClick: (item) => onSelect(item),
  }
  ```

- `<object> options` - объект с опциями для таблицы

  Пример:

  ```javascript
  {
    ...rest,
    options: { fullSize: true, fullBorders: true },
  }
  ```

## Пример использования:

```javascript
const columns = [
  {
    text: "Подразделение",
    value: "name",
    itemsCount: (item) =>
      item.name !== "Уволенные"
        ? filterEmployees(employees, item.name).length
        : null,
  },
];

const actions = (item) => [
  {
    onClick: () => getEmployeesByWorkshopListPdfText(item.employees, item.name),
    icon: "print",
    text: "Печать",
    isOutside: true,
  },
];

<Table
  columns={columns}
  data={data}
  loading={{ isLoading }}
  actions={actions}
/>;
```
