dev.js is an internal development tool. It takes care of all Less compiling and JavaScript transformations.

To use it, simply run `node dev.js`, navigate to `localhost:8081` to see current configurations.

Common Issues:

1. **My JavaScript file is not compiling:**
Make sure you created a corresponding directory under output path, for example, if you have `JS_PATH/my_lib`, then please manually create `JS_OUT_PATH/my_lib`.

2. **My Less file is not compiling:** Restart the dev tool.

## Less.js Compiling
You can **automatically** compile Less files using this tool, there are two configuration constants you can find in the file.

`LESS_PATH` - Which directory to look for file changes, **any file change** (except .css file changes) will trigger a recompile for all configured files.

`LESS_FILES` - Input and output mapping, array of array with following format:
```js
const LESS_FILES = [
    [input_less_path, output_css_path],
    [input_less_path, output_css_path],
    ...
]
```

## JavaScript Transformation and Bundling
You can also automatically transform newer JavaScript files to browser compatible versions, also resolve all require statements, and compress the output.

There are four configuration constants:

`JS_PATH` - Which directory to look for file changes, any file change will result in a recompile, **ALL** JavaScript files will be transformed, and the transformed version will be written to `JS_OUT_PATH`.

`JS_WINDOWS_PATH` - Same as `JS_PATH`, just a windows version with forward slashes.

`JS_OUT_PATH` - Which directory should the transformed files be saved.

`JS_FILES` - List of files to bundle using Browserify and compress using Uglify.

```js
const JS_FILES = [
    [input_js_path, output_js_path],
    [input_js_path, output_js_path],
    ...
]
```