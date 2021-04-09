# useForm хук

## Использование

`import { useForm } from 'Utils/hooks';`

## Принимаемые параметры:

- `defaultInputs` - массив полей формы

  Пример:

  ```javascript
  { name: 'name', defaultValue: '', isRequired: true },
  { name: 'legalEntity', defaultValue: [] }
  { name: 'contacts', defaultValue: [], isRequired: true, isValid: true }
  ```

  `name` - имя поля

  `defaultValue` - дефолтное значение

  `isRequired` - является ли поле обязательным (опционально)

  `isValid` - является ли поле корректно заполненным (опционально)

## Возвращаемые параметры:

- `formIsValid` - метод позволяющий определить корректность заполнения всех обязательный полей.

  Пример:

  ```javascript
  formIsValid();
  ```

- `formInputs` - объект с полями формы, хранит значения полей

  Пример:

  ```javascript
  formInputs.date;
  ```

- `hideError` - метод для того, чтобы убрать ошибку у конкретного поля

  Пример:

  ```javascript
  hideError('date');
  ```

- `handleInputChange` - метод обработки нового значения поля формы. Выполняет валидацию нового значения обязательных полей в зависимости от типа объекта

  Пример:

  ```javascript
  onChange={({ target }) => handleInputChange('comment', target.value)};
  ```

- `errorWindow` - React компонент ErrorWindow, сообщающий об ошибках заполнения обязательных полей, если таковые обнаружились при выполнении метода formIsValid

  Пример:

  ```react
  <div>
  {errorWindow}
  </div>
  ```

- `updateFormInputs` - метод необходимый при массовом обновлении данных формы, например в формах редактирования после получения ответа на GET-запрос. Также выполняет валидацию полей.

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
