npm test -- --files **/about.component.spec*
npm test -- --files **/myapp/**/*.spec*

or modifi your test and add f in describe function  or f in it funcion like this:

`export function main() {`
  `fdescribe('gera-gitacao-itbi.spec', () => {`
    `beforeEach(() => {`
    `});`

    `it('some test', () => {`
      `expect(...).toBe(...);`
    `});`
  `});`
`}`


or

`export function main() {`
  `describe('gera-gitacao-itbi.spec', () => {`
    `beforeEach(() => {`
    `});`

    `fit('some test', () => {`
      `expect(...).toBe(...);`
    `});`
  `});`
`}`
