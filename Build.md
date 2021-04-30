
LiteJS can combine and minimize your web project with ease.


No extra configuration files needed
-----------------------------------

Write a working code from beginning
and declare your minification rules in your html file
when you are ready.

Write dev.html file

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="UTF-8">
		<!-- use `min` attribute to specify minification -->
		<link rel="stylesheet" href="app.css" min="min.css">
		<!-- `min` without a value will append to previous file -->
		<link rel="stylesheet" href="theme.css" min>
	</head>
	<body>
		<script src="app.js" min="min.js"></script>
		<script src="model.js" min></script>
		<!-- exclude file from production code -->
		<script src="debug.js" exclude></script>
	</body>
</html>
```

Run command `lj build --out=index.html dev.html` to get minimized index.html

```html
<!DOCTYPE html><html><head><meta charset="UTF-8"><link rel="stylesheet" href="min.css"></head><body><script src="min.js"></script></body></html>
```

 - `min.css` and `min.js` will contain all necessary code
 - run `lj build` without options will use options saved in `package.json#/litejs/build`  
   `"litejs": {"build":["--out=ui/index.html ui/dev.html"]}`


## Supported attributes for `LINK` and `SCRIPT` elements

 - **banner** - Add banner to minimized file.
 - **exclude** - Exclude file from production code.
 - **if** - Add load condition when dynamic code loader is used.
 - **inline** - Embed content to html file. Useful for dynamic code loader to save one round-trip.
 - **min** - Minimize content to target file. `{hash}` will be replaced with git abbrev hash for that file.
 - **cat** - Build src file from specified files. Use comma or whitespaces as delimiter for multiple files.
 - **drop** - [Configuration Flags](#configuration-flags).

[[Path-Expansion]] can be used with `min` and `cat` attributes.

More examples

```html
<script src="load.js" inline cat="@litejs/ui/load"></script>
<script src="polyfill.js" min="%.min.js" cat="@litejs/ui/polyfill/es5.js" if="!Function.prototype.bind"></script>
<script src="a.js" min="%.min.js?{hash}" banner="MIT LICENSE" cat="@litejs/ui,%/model"></script>

```


Configuration Flags
--------------------

Some code can be between toggleable comments.
With `drop` attribute the builder will flip that comment.

`drop="ie8"` will change

```javascript
/*** ie8 ***/
function a(){
	// some code
}
/*/
function a(){}
/**/
```

into

```javascript
/*** ie8 ***
function a(){
	// some code
}
/*/
function a(){}
/**/
```

Often the `else` part can be omitted
and the flag is used just for removing some code.



