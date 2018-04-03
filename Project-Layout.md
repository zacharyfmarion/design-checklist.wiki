## Folder Structure

```
public/            <-- Where the index.html that will be compiled goes
scripts/           <-- Scripts for serving a dev version of the site and building a prod version
src/               <-- Where all the code that will be compiled goes
  scenes/          <-- Toplevel scenes that are mapped to routes
  components/      <-- Reusable components used throughout different scenes
  stores/          <-- Global mobx stores that can be accessed from any component
  constants/       <-- Constants
  assets/          <-- Images, svgs, and other static assets
  helpers/         <-- Helper functions
  types/           <-- Flow type declarations
  index.js         <-- Entry point into the application
```

## More on the src folder

### Scenes

Scenes are just components that are rendered as routes in the main `index.js` file. Note that `constants/app.js` exposes an array called `scenes` which is what is used to actually render the routes. If you want to add a scene, first make a new folder in `scenes` and export a component, following the same format as the other scenes. Then add an object to the array in `constants/app.js`. The scene should then be visible in the sidebar of the app once a project is chosen.

### Compnenents

Components is where all reusable components go. Currently some design primitives are defined if the differ significantly from the ones that antd provides - for example the `<Button />` component. Using some webpack magic, components can be declared without using relative imports. So regardless of where you are in the project you can access the Button component with `import Button from 'components/Button'` instead of `import Button from '../../../components/Button'`.

### Stores