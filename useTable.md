# useTable

## Использование

`import { useTable} from 'Utils/hooks';`

## Принимаемые параметры:

- `data` - массив данных

## Пример использования:

```javascript
const columns = [
    {
      text: 'Подразделение',
      value: 'name',
      itemsCount: (item) =>
        item.name !== 'Уволенные'
          ? filterEmployees(employees, item.name).length
          : null,
    },
  ];

  const nestedColumns = [
    {
      text: 'ФИО',
      value: 'lastName',
      formatFn: (item) => `${item.lastName} ${item.name} ${item.middleName}`,
    },
    {
      text: 'Дата рождения',
      value: 'dateOfBirth',
      formatFn: ({ dateOfBirth }) => formatDateString(dateOfBirth),
    },
    { text: 'Гражданство', value: '' },
    { text: 'Должность', value: 'position' },
  ];

  const actions = (item) => [
    {
      onClick: () =>
        getEmployeesByWorkshopListPdfText(item.employees, item.name),
      icon: 'print',
      text: 'Печать',
      isOutside: true,
    },
  ];

  const actionsNested = (item) => [
    {
      elementType: 'edit',
      title: 'Редактирование сотрудника',
      link: `/dispatcher/employees/edit/${item.id}`,
      isRendered: userContext.userHasAccess([
        'ROLE_ADMIN',
        'ROLE_DISPATCHER',
        'ROLE_ENGINEER',
        'ROLE_WORKSHOP',
      ]),
    },
    {
      elementType: 'delete',
      title: 'Удаление сотрудника',
      onClick: () => deleteItem(item.id),
      isRendered: userContext.userHasAccess(['ROLE_ADMIN']),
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
      fieldName: 'employees',
    },
  });
```