# Pagination Component
`vuetable` comes with two `vuetable-pagination` components
- `vuetable-pagination` (_default_), which is suitable for a small number of pages as
all the pages will listed out horizontally.
- `vuetable-pagination-dropdown`, which does not take up much space as all the pages will
put inside a dropdown for the user to select.

If you want, you can make your own pagination component to display how the pagination
would look like and interact with the user. You can see a sample in
[Using vuetable with Twitter's Bootstrap](https://github.com/ratiw/vue-table/wiki/Using-%60vuetable%60-with-Twitter's-Bootstrap) section.

`vuetable` provides a `paginationMixin` to help creating custom pagination component
an easy task. Please see the source code as it is very straight forward, but you will
need some knowledge about Vue.js.
