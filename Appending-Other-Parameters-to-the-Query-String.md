# Appending Other Parameters to the Query String
If you have other information that you would like to pass to the server during the request
of data, you can do so by putting them in the `append-params` property.
```html
	<div id="app">
	    <vuetable
	        api-url="/api/users"
	        :fields="columns"
	        :append-params="moreParams"
	    ></vuetable>
    </div>

    <script>
		new Vue({
			el: '#app',
			data: {
				moreParams: [
					'persist=true',
					'only=Supervisor'
				]
			}
		})
    </script>
```
