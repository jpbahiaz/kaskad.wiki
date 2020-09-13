## addListener
```js
function addListener(event: string, listener: EventListenerOrEventListenerObject): <T extends HTMLElement>(element: T) => T
```
Bind event listener to given element:
``` js
const element = document.querySelector('.element')

const sameElement = addListener('click', (event) => {
  console.log('bind click event!', event)
})(element)
```
## addListeners
```js
function addListeners(listeners: [ string, EventListenerOrEventListenerObject ][]): <T extends HTMLElement>(element: T) => T
```
Bind event listeners to given element:
``` js
const element = document.querySelector('.element')

const sameElement = addListeners([
  [ 'click', (event) => console.log('bound click event!', event) ],
  [ 'mouseover', (event) => console.log('bound mouseover event!', event ],
])(element)
```
## appendTo
```js
function appendTo(parent: HTMLElement): <T extends HTMLElement>(element: T) => T
```
Append element to given parent:
``` js
const parent = document.querySelector('.parent')
const childElement = document.createElement('span')

const sameChildElement = appendTo(parent)(childElement)
```
## appendAllTo
```js
function appendAllTo<T extends HTMLElement>(parent: T): (elements: HTMLElement[]) => T
```
Append element to given parent:
``` js
const parent = document.querySelector('.parent')
const child1 = document.createElement('label')
const child2 = document.createElement('input')

const sameParent = appendAllTo(parent)([
  child1,
  child2
])
```
## createElement

## mutate

## mutator

## removeListener