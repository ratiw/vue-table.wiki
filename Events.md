`vuetable` uses events to communicate with its parent (Vue.js instance) and its pagination child component.
This allows the parent Vue.js instance and pagination component to tap into those events to modify the behavior
of `vuetable` with ease. It also exposes some events that allow the main Vue.js instance to control it via those
events.

Please note the **type** of event below. The _dispatch_ ones mean `vuetable` itself triggers the events while
_listen_ means it listens to those events from the current vm.

#### # **vuetable:action**
- Type: _dispatch_
- Arguments:
	- `{String} name` -- name of the action defined in `item-actions` prop
	- `{Object} data` -- the data item of that row.

- Usage:

	This event will be triggered when the user click on any item action defined in the 'item-actions' property.

---

#### # **vuetable:loading**
- Type: _dispatch_
- Arguments: _none_

- Usage:

	This event will be triggered **before** `vuetable` starts to request the data from the server.
	This is useful for triggering the display of loading image.

---

#### # **vuetable:load-success**
- Type: _dispatch_
- Arguments:
	- `{Object} response` -- the response returned from the server

- Usage:

	This event will be triggered when the data was successfully loaded from the server.

---

#### # **vuetable:load-error**
- Type: _dispatch_
- Arguments:
	- `{Object} response` -- the response returned from the server

- Usage:

	This event will be triggered when up the data cannot be retrieved from the server or the server
	responses with an error.

---

#### # **vuetable:loaded**
- Type: _dispatch_
- Arguments: _none_

- Usage:

	This event will be triggered **after** `vuetable` got response
	back from the server. This event does not indicate whether the request was successful
	or failed. It just indicates that the request is finished and it got the response back.

	This is useful for ending/hiding the loading image.

---

#### # **vuetable:reload**
- Type: _listen_
- Arguments: _none_

- Usage:

	This event will force `vuetable` to reload the data from the server using the current value of parameters.
	However, the page number will not be reset.

---

#### # **vuetable:refresh**
- Type: _listen_
- Arguments: _none_

- Usage:

	This event will force `vuetable` to reload the data from the server and the page number will be reset to 1.
	It's the same as using `goto-page` page event to load page 1.

---

#### # **vuetable:goto-page**
- Type: _listen_
- Arguments:
	- `{String} page` -- the target page number, `prev`, or `next`

- Usage:

	This event will tell `vuetable` to jump to the previous (`prev`), next (`next`), or a specific
	page number.

---

#### # **vuetable:row-changed**
- Type: _dispatch_
- Arguments:
	- `{Object} data` -- the currect data item

- Usage:

	This event will be triggered when `vuetable` loops through the data during table row rendering.
	This will be useful if you want to do some processing with the data, e.g. summing up the values.

	> Important!
	> Please note that you MUST NOT change the pass-in data item or try to update any instance data during this event, or it will cause **"indefinite update loop"**. The only way to work inside this event is to use the variable define outside of Vue.js instance

---

#### # **vuetable:row-clicked**
- Type: _dispatch_
- Arguments:
	- `{Object} data` -- the currect data item
	- `{Object} event` -- the MouseObject event

- Usage:

	This event will be triggered when the user clicked on any column in the row. You can use the pass-in
	event object to target the DOM element that you want to manipulate. The pass-in data item argument is the
	actual data that `vuetable` received from the server and it is reactived. Which means if you changed its
	value, the data displayed in the table will also be changed.

	> Changing the pass-in data in this event will not cause **"indefinite update loop"**
	> However, the change only affects the current displaying data. It does not change anything on the server side.

---

#### # **vuetable:cell-clicked** (v.1.2.1)
- Type: _dispatch_
- Arguments:
	- `{Object} data` -- the currect data item
	- `{Object} field` -- the field object that causes this event
	- `{Object} event` -- the MouseObject event

- Usage:

	This event will be triggered when a cell in the tabel body has been clicked.

---

#### # **vuetable:cell-dblclicked**
- Type: _dispatch_
- Arguments:
	- `{Object} data` -- the currect data item
	- `{Object} field` -- the field object that causes this event
	- `{Object} event` -- the MouseObject event

- Usage:

	This event will be triggered when a cell in the table body has been double-clicked.

---

#### # **vuetable:detail-row-clicked** (v.1.2.0)
- Type: _dispatch_
- Arguments:
	- `{Object} data` -- the currect data item
	- `{Object} event` -- the MouseObject event

- Usage:

	This event will be triggered when an area of detail row has been clicked.

---

#### # **vuetable:set-options**
- Type: _listen_
- Arguments:
	- `{Object} options` -- object containing prop names and their associated values

- Usage:

	Use this event to programmatically set to `vuetable`'s props from the main Vue instance.

    ```javascript
    new Vue({
    	ready: function() {
        	this.$broadcast('vuetable:set-options', {
            	'tableClass' : "table table-bordered table-striped table-hover",
            	'ascendingIcon' : "glyphicon glyphicon-chevron-up",
	            'descendingIcon' : "glyphicon glyphicon-chevron-down"
    	    })
    	},
    })
    ```

---

#### # **vuetable-pagination:change-page**
- Type: _listen_
- Arguments:
	- `{String} page` -- the target page number, `prev`, or `next`

- Usage:

	The same as `vuetable:goto-page` event.
