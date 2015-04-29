The following snippet permanently deletes your last 10 Pocket items from your list using `Pocket#get()` and `Pocket#send()`:

```js
var Pocket = require('pocket-promise')
var config = require('./config.json')

var pocket = new Pocket(config)

// Delete the 10 last items from your list.
pocket.get({
  count: 10
}).then(function (items) {
  var list = Object.keys(items.list)
  var actions = list.map(function (item_id) {
    return {
      action: 'delete',
      item_id: item_id
    }
  })
  if (actions.length) {
    pocket.send({
      actions: actions
    }).then(pretty).catch(pretty)
  }
})

function pretty (data) {
  console.log(JSON.stringify(data, null, 2))
}
```

### Output:

```json
{
  "action_results": [
    true,
    true,
    true,
    true,
    true,
    true
  ],
  "status": 1
}
```