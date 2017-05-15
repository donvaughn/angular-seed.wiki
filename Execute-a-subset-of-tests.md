First please note that all jasmine suites (_describe()_) have to be wrapped in a _main()_ function in _.spec.ts_ files.

### Run a subset of _describe_ (suites)

Prepend an **'f'** to each of the _describe_() you wish to include. All other elements not starting with 'f' will henceforth be ignored when running _npm test_:

    export function main() {
      fdescribe('my suite', () => {
        beforeEach(() => {...});
        it('my spec', () => {...});
      });
    }


### Run a subset of _it_ (specs)

Prepend an **'f'** to each of the _it_() you wish to include. All other elements not starting with 'f' will henceforth be ignored when running _npm test_:

    export function main() {
      describe('my suite', () => {
        beforeEach(() => {...});
        fit('my spec', () => {...});
      });
    }

