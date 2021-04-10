# useTable

## Использование

`import { useTable} from 'Utils/hooks';`

## Принимаемые параметры:

- `data` - массив данных

- `columns` - массив столбцов таблицы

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

- `actions` - функция для получения действий для элемента таблицы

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

- `loading` - объект с информацией о загрузке

  Пример:

  ```javascript
  const loading = {
    isLoading,
    itemsPerPage: 20, //опционально
  };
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
