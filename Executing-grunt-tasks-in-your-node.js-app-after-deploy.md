Open your package.json and add a ``postinstall`` hook to the ``scripts``section:

```javascript
{
  "name": "my-platform-app",
  "scripts": {
    "start": "node index.js",
    "postinstall": "grunt my-grunt-task"
  },
  "dependencies": {
    "express": "^4.0.0"
  }
}

```

A full list of supported hooks can be found [here](https://docs.npmjs.com/misc/scripts).