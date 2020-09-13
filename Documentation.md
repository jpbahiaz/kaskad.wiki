## addListener
```js
function addListener(
  event: string,
  listener: EventListenerOrEventListenerObject
): <T extends HTMLElement>(element: T) => T
```
Bind event listener to given element. The last call returns the element.
``` js
const element = document.querySelector('.element')

const sameElement = addListener('click', (event) => {
  console.log('bind click event!', event)
})(element)
```
## addListeners
```js
function addListeners(
  listeners: [ string, EventListenerOrEventListenerObject ][]
): <T extends HTMLElement>(element: T) => T
```
Bind event listeners to given element. The last call returns the element.
``` js
const element = document.querySelector('.element')

const sameElement = addListeners([
  [ 'click', (event) => console.log('bound click event!', event) ],
  [ 'mouseover', (event) => console.log('bound mouseover event!', event ],
])(element)
```
## appendAllTo
```js
function appendAllTo<T extends HTMLElement>(parent: T): (elements: HTMLElement[]) => T
```
Append element to given parent. The last call returns the parent.
``` js
const parent = document.querySelector('.parent')
const child1 = document.createElement('label')
const child2 = document.createElement('input')

const sameParent = appendAllTo(parent)([
  child1,
  child2
])
```
## appendTo
```js
function appendTo(parent: HTMLElement): <T extends HTMLElement>(element: T) => T
```
Append element to given parent. The last call returns the element.
``` js
const parent = document.querySelector('.parent')
const childElement = document.createElement('span')

const sameChildElement = appendTo(parent)(childElement)
```
## createElement
```js
function createElement(
  {
    [index: string]: unknown;
    nodeName: string;
    listeners: [ string, EventListenerOrEventListenerObject ][]
  },
  mutatorCallback?: () => void
): HTMLElement | [ HTMLElement, elementMutator ]
```
Create html element based on `nodeName` and apply other given properties to the element. Default return is a div element if no `nodeName` passed.
``` js
const element = createElement({
  nodeName: 'span',
  innerText: 'createElement works!',
  className: 'create-span bg-blue',
})

console.log(element)
// <span class="create-span bg-blue">createElement works!</span>
```
You can bind event listeners on element creation.
``` js
const element = createElement({
  innerText: 'createElement with event binding works!',
  className: 'create-div bg-yellow',
  listeners: [
    [ 'click', (event) => { console.log('Click event bound!') } ],
    [ 'mouseleave', (event) => { console.log('Mouseleave event bound!') } ],
  ]
})
```
If `mutatorCallback` argument is present, createElement returns an array with the created element and the element [mutator](https://github.com/jpbahiaz/kaskad/wiki/Documentation#mutator) function.
``` js
const [ element, mutateElement ] = createElement(
  {
    innerText: 'createElement with mutator works!',
    className: 'create-div bg-black',
  },
  (el, prevEl) => {
    console.log('current element: ', el)
    console.log('previous element: ', prevEl)
  }
)

console.log(element)
// <span class="create-span bg-blue">createElement with mutator works!</span>

mutateElement('innerText', 'Changing text with mutator!')
// current element: <span class="create-span bg-blue">Changing text with mutator!</span>
// previous element: <span class="create-span bg-blue">createElement with mutator works!</span>
```
## mutate
```js
function mutate(prop: string, value: unknown): (entity: any) => any
```
Mutate a prop of the given entity with the passed value. The last call returns the mutated entity. Mutations are by reference to permit this function to work with DOM elements.
``` js
const person = { name: 'Zica', age: 21 }
const samePerson = mutate('age', 22)(person)

console.log(person, samePerson)
// { name: 'Zica', age: 22 } { name: 'Zica', age: 22 }
```
## mutator
```js
function mutator(
  entity: any,
  callback: (entity: any, prevEntity: any) => void
): (prop: string, value: unknown) => any
```
Generate a mutator function that changes the referenced entity. On generated mutator call executes a callback giving as arguments the current entity and the previous entity. The last call returns the mutated entity.
``` js
const personMutator = mutator(
  { name: 'Zica', age: 22 },
  (current, previous) => {
    console.log('current: ', current)
    console.log('previous: ', previous)
  }
)

personMutator('name', 'Batman')
// current: { name: 'Batman', age: 22 }
// previous: { name: 'Zica', age: 22 }

personMutator('age', 33)
// current: { name: 'Batman', age: 33 }
// previous: { name: 'Batman', age: 22 }
```
## removeListener
```js
function removeListener(
  event: string,
  listener: EventListenerOrEventListenerObject
): <T extends HTMLElement>(element: T) => T
```
Unbind event listener from given element. The last call returns the element.
``` js
const element = document.querySelector('.element')
const logEvent = (event) => console.log(event)
element.addEventListener('click', logEvent)

const sameElement = removeListener('click', logEvent)(element)
```