To test the website code, and collect coverage results, I use [Jest](https://jestjs.io/) (alongside [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)).

To run the project tests, and collect coverage results into **coverage-results** folder, run
```
npm test
```
which is an alias to `jest` command, looking **package.json** scripts object. So, with you have Jest globally installed in your machine, running
```
jest
```
will have the same result. If you have it only locally installed (in the **node_modules** of the project), running
```
npx jest
```
will have the same result.

Project's Jest configuration is stored in the **jest.config.ts** file, in the root directory. `bail` option is interesting for CI solutions, as Jest stops at first test failed.

To run an individual test file, run
```
npx jest path/to/file.test.tsx
```

To run jest in watch mode, pass the `--watch` flag.

To run jest without collecting coverage results, pass the `--coverage=false` flag.

For more information, check [Jest CLI Options](https://jestjs.io/docs/cli).