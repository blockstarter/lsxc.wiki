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
update-rate = ([name, stats])->
    store.coins[name].usd-price = stats.usd-price
update-car = (local-race, car)-->
    local-car =
        local-race.cars |> find (.symbol is car.symbol)
    local-car <<<< car
process-race = (race)->
    local-race =
        store.races |> find (.race-eth-address is race.race-eth-address)
    #race.cars |> each update-car local-race
    update-prop = (name)->
        local-race[name] = race[name]
    race |> Object.keys |> each update-prop
get-rate = (race-eth-address)->
    store.races |> find (.race-eth-address is race-eth-address)
io.on \info, (data)->
    { field1, field2 } = data
    ...
save-store = !->
    #local-storage.set-item(\store, stringify toJS store)
Main = observer ({store, io})->
    save-store!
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

