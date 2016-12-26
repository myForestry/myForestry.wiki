## Front End
myForestry is built with [React] (https://facebook.github.io/react/) and [Redux] (http://redux.js.org/) at it's core and incorporates several react and redux community driven libraries.

### Getting started
Setting up development on the front end is as simple as:

`npm install && gulp serve:client`

When creating new React components, in order to maintain consistency, it is recommended that we use [React Create Component](https://www.npmjs.com/package/rcc-cli):

`npm install rcc-cli -g`

### Gulpfile && Webpack
We utilize a combination of gulp and webpack for our front end build tools.

Primary dev libraries (not including an array of gulp, babel, and webpack plugins): 
- [Webpack](https://webpack.github.io/)
- [Gulp](http://gulpjs.com/)
- [Babel](https://babeljs.io/)


### Front End File Structure
```
       |-- public
          |-- actions // - All HTTP requests and action creators to the server and external APIs.
              |-- ExampleActions.js
          |-- components // - "Dumb" components. Only handle the rendering and view layer.
              |-- Example.jsx
          |-- constants // - Declaration of redux actions: export const EXAMPLE_ACTION = EXAMPLE/EXAMPLE_ACTION;
              |-- ExampleConstant.js
          |-- containers // - State-aware "smart" components. Handle heavy logic and lifecycle methods.
              |-- ExampleContainer.jsx
          |-- reducers // - Redux reducers. Accept an action and return an updated state.
              |-- exampleReducer.js
          |-- less // - All files responsible for styling.
              |-- example.less
          app.js // - Root of the application.
          routes.js // - Exports an object that contains route definition and corresponding containers.
          store.js // - Establish a redux store and handle middleware.
```
