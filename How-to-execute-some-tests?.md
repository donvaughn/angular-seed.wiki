### 1 - You can run 
npm test -- --files **/about.component.spec*
npm test -- --files **/myapp/**/*.spec*


### 2 - You can modify your test and add letter f in describe function or in it funcion like this:

### funtion describe example

export function main() {
  fdescribe('gera-gitacao-itbi.spec', () => {
    beforeEach(() => {
    });

    it('some test', () => {
      `expect(...).toBe(...);
    });
  });
}


### funtion it example

export function main() {
  describe('gera-gitacao-itbi.spec', () => {
    beforeEach(() => {
    });

    fit('some test', () => {
      expect(...).toBe(...);
    });
  });
}
