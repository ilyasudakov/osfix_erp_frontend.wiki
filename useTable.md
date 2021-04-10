# useTable

## Использование

`import { useTable } from 'Utils/hooks';`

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

- `<array> dependancy` - массив переменных, при изменении которых useTable запустит ререндер

  Пример:

  ```javascript
  {
    ...rest,
    dependancy: [], //default
    dependancy: [searchQuery], //При изменении searchQuery - ререндер Table
  }
  ```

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

const nestedColumns = [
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

const actions = (item) => [
  {
    onClick: () => getEmployeesByWorkshopListPdfText(item.employees, item.name),
    icon: "print",
    text: "Печать",
    isOutside: true,
  },
];

const actionsNested = (item) => [
  {
    elementType: "edit",
    title: "Редактирование сотрудника",
    link: `/dispatcher/employees/edit/${item.id}`,
    isRendered: userContext.userHasAccess([
      "ROLE_ADMIN",
      "ROLE_DISPATCHER",
      "ROLE_ENGINEER",
      "ROLE_WORKSHOP",
    ]),
  },
  {
    elementType: "delete",
    title: "Удаление сотрудника",
    onClick: () => deleteItem(item.id),
    isRendered: userContext.userHasAccess(["ROLE_ADMIN"]),
  },
];

// useTable
const [table] = useTable({
  data,
  isLoading,
  columns,
  actions,
  nestedTable: {
    isLoading,
    columns: nestedColumns,
    actions: actionsNested,
    fieldName: "employees",
  },
});
```
