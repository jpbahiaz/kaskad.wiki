## addListener
```js
function addListener(
  event: string,
  listener: EventListenerOrEventListenerObject
): <T extends HTMLElement>(element: T) => T
```
Bind event listener to given element. Last call returns the element.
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
Bind event listeners to given element. Last call returns the element.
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
Append element to given parent. Last call returns the parent.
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
Append element to given parent. Last call returns the element.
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

## mutator

## removeListener