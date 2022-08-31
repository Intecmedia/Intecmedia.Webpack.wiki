1. Как мы помним, `Barba.js` это фреймворк для беcшовной навигации между страницами -- `page transitions`. 

* Реализовано это через `XHR` запрос и подмену части страницы.
* Так же все этапы анимации легко кастомизируются через события: `beforeleave`, `befoterenter`, `afterenter`, `afterleave`...

2. Классический подход организации js-кода -- на событие `domready` сделать `querySelector('.component-class')`. 

* Но это не подходит для `barba.js` -- т.к. серединка меняется через внутренние механизмы `barba.js`.
* Легко запутаться при большом количестве js-кода

3. Идея `AbstractComponent` минимальная:

* Сделать обвязку `querySelector('[data-component="SomeClass"]')`
* При событии `barba.enter` (когда создается новая часть страницы) вызывать `AbstractComponent.init`
* При событии `barba.leave` (когда уничтожается старая часть страницы) вызывать `AbstractComponent.destroy`. Это важно для контроля утечек памяти.

4. Что вам важно помнить и знать при создании нового компонента:

* `data-component="SomeName"` равен имени классу `class SomeName extends AbstractComponent`
* Инициализацию вашего компонента делайте в `AbstractComponent.init` -- например `addEventListener` или создание ресурсов из сторонних библиотек.
* Не путай `AbstractComponent.init` и `AbstractComponent.construct` -- конструктор вызывается раньше чем `init`, и обычно подходит для `this.onClick = this.onClick.bind(this)`
* Не забывай уничтожать сложные объекты в `AbstractComponent.destroy` -- например `removeEventListener` или уничтожение ресурсов сторонних библиотек.
