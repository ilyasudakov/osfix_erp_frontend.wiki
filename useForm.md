# useForm хук

## Использование

`import { useForm } from 'Utils/hooks';`

## Принимаемые параметры:

- `<array> defaultInputs` - массив полей формы

  Пример:

  ```javascript
  { name: 'name', defaultValue: '', isRequired: true },
  { name: 'legalEntity', defaultValue: [] }
  { name: 'contacts', defaultValue: [], isRequired: true, isValid: true }
  ```

  `<string> name` - имя поля

  `<any> defaultValue` - дефолтное значение

  `<bool> isRequired` - является ли поле обязательным (опционально)

  `<bool> isValid` - является ли поле корректно заполненным (опционально)

## Возвращаемые параметры:

- `<func> formIsValid` - метод позволяющий определить корректность заполнения всех обязательный полей.

  Пример:

  ```javascript
  formIsValid();
  ```

- `<object> formInputs` - объект с полями формы, хранит значения полей

  Пример:

  ```javascript
  formInputs.date;
  ```

- `<func> hideError` - метод для того, чтобы убрать ошибку у конкретного поля

  Пример:

  ```javascript
  hideError('date');
  ```

- `<func> handleInputChange` - метод обработки нового значения поля формы. Выполняет валидацию нового значения обязательных полей в зависимости от типа объекта

  Пример:

  ```javascript
  onChange={({ target }) => handleInputChange('comment', target.value)};
  ```

- `<React.Component> errorWindow` - React компонент ErrorWindow, сообщающий об ошибках заполнения обязательных полей, если таковые обнаружились при выполнении метода formIsValid

  Пример:

  ```react
  <div>
  {errorWindow}
  </div>
  ```

- `<func> updateFormInputs` - метод необходимый при массовом обновлении данных формы, например в формах редактирования после получения ответа на GET-запрос. Также выполняет валидацию полей.

  Пример:

  ```javascript
  getRequestById(id)
    .then((res) => res.json())
    .then((oldRequest) => {
      updateFormInputs({
        date: oldRequest.date,
        requestProducts: oldRequest.requestProducts,
        comment: oldRequest.comment,
        factory: oldRequest.factory,
        sum: oldRequest.sum,
        client: oldRequest.client,
        clientId: oldRequest.client ? oldRequest.client.id : 0,
      });
    });
  ```

## Пример использования:

```javascript
const requestsDefaultInputs = [
  { name: 'date', defaultValue: new Date(), isRequired: true, isValid: true },
  { name: 'comment', defaultValue: '' },
  { name: 'factory', defaultValue: 'lemz' },
  { name: 'sum', defaultValue: 0 },
  { name: 'clientId', defaultValue: 0, isRequired: true },
];
const {
  handleInputChange,
  formInputs,
  hideError,
  formIsValid,
  errorWindow,
} = useForm(requestsDefaultInputs);
```
