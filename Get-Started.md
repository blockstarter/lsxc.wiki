Use this command to compile everything in 1 html file

Client Advanced Example
```livescript
require! {
    \mobx-react : { observer }
    \mobx : { observable, toJS }
    \react-dom : { render }
    \react
    \./app.ls
    \prelude-ls : { obj-to-pairs, pairs-to-obj, map, each, concat, filter, find }
    \localStorage
    \./data-scheme.ls
    \socket.io-client : socket
    \./router.ls : { restore-router, goto }
}
{ parse, stringify } = JSON
io = socket \/
window.io = io
store = observable data-scheme
io.on \connect , ->
io.on \info, (data)->
    { field1, field2 } = data
    ...
Main = observer ({store, io})->
    app { store }
window.store = store
window.goto = (name)->
    goto name, store
window.onpopstate = (event, state)-> 
    goto event.state.page, store
restore-router store
window.onload = ->
    render do
        Main.pug( store=store )
        document.body.append-child document.create-element \app
```

```bash
lsxc -whpsfkbc client.ls
```

