# useFormWindow

## Использование:

`import { useFormWindow } from 'Utils/hooks';`

## Принимаемые параметры:

- `<string> windowTitle` - название окна FormWindow. Отображается в верхней панели окна.

- `<any> content` - контент FormWindow. Можно передавать любой тип данных, валидных для рендера.

- `<array> updates` - Список переменных, при обновлении которых должен выполняться ререндер FormWindow.

- `<object> headerButton` - Объект с данными для кнопки в хедере окна.

  Пример:

  ```javascript
  {
    ...rest,
    headerButton: {
      name: 'Создать запись',
      path: '/path/to',
    }
  }
  ```

## Возвращаемые параметры:

- `<func> toggleFormWindow` - метод, меняющий состояние showWindow на противоположное. Идентично:

  ```javascript
  setShowWindow(!showWindow);
  ```

- `<React.Component> formWindow` - компонент FormWindow.

  Пример:

  ```javascript
  <div>{formWindow}</div>
  ```

- `<bool> showWindow` - булеан переменная, показывающая открыто ли окно FormWindow.

  Пример:

  ```javascript
  <div>{formWindow}</div>
  ```

## Пример использования:

```javascript
const { formWindow, toggleFormWindow } = useFormWindow(
  "Выбор клиента",
  <div>
    <span>Контент</span>
    <button></button>
  </div>,
  []
);
```
