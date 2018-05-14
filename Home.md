App.Locals()
* rootDir
* mountPaths


Routes: app.[all,get,post](path, handler)
* Paths
  * Strings or Regex
  * /path/to/:param1/:param2
* functions(req, res, params)
response.[download, end, json, jsonp, redirect, render, send, sendFile, sendStatus]

app.get(path, callback)
app.post(path, callback)
app.parameter()
app.render()
