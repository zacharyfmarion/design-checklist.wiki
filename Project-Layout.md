## Folder Structure

```python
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