## `WAGTAILSEARCH_BACKENDS`

The setting that controls all search behaviour. Multiple backends can be active at once; `WAGTAILSEARCH_BACKENDS` is a dict that provides a mapping from backend names to a dict of configuration options. At minimum this contains a backend named `default`; if this is not explicitly provided then a default of `{"BACKEND": "wagtailsearch.backends.database"}` will be implicitly used.

Recognised options within a `WAGTAILSEARCH_BACKENDS` entry are:
* `BACKEND` (required) - the dotted path to the module containing the backend class - in the form `wagtailsearch.backends.elasticsearch7` (preferred) or `wagtailsearch.backends.elasticsearch7.Elasticsearch7SearchBackend` (legacy)
* `AUTO_UPDATE` (default: True) - indicates whether the index should be updated automatically when a model instance is created, updated or deleted
* `INDEX` (default: `"default"`) - name of the index, or a prefix for index names in the case that the backend manages multiple indexes. What this is used for, if anything, is backend-specific.

All other options are backend-specific.

## Backends

A backend is the entry point for all search and indexing functionality. Any request to index an object for searching or to perform a search query will be directed at a backend.

To retrieve a backend instance, call: `wagtailsearch.backends.get_search_backend(backend="default", **kwargs)`. The passed name will typically be an identifier from WAGTAILSEARCH_BACKENDS, but can be a dotted path to the backend module itself. All options from the WAGTAILSEARCH_BACKENDS entry (except for BACKEND), along with kwargs passed to this function, will be passed to the backend class constructor as a `params` dict.

A backend is a subclass of `wagtailsearch.backends.base.BaseSearchBackend`. When a backend path is specified as a module path such as `wagtailsearch.backends.elasticsearch7`, `get_search_backend` will look for a class named SearchBackend within that module.

Backends implement the following API:

* `backend.get_index_for_model(model)`
  Returns the index to be used for the given model.
* `backend.get_index_for_object(obj)`
  Returns the index to be used for the given model instance.
* `backend.all_indexes()`
  Returns a list of all indexes used by this backend.
* `backend.refresh_index()`
  Refreshes all indexes used by this backend. This performs any housekeeping required by the index so that recently-updated data is visible to searches. Not all backends require this - for the ones that don't, this is a null operation.
* `backend.reset_index()`
  Resets all indexes used by this backend. This deletes all data from the indexes.
* `backend.add(obj)`
  Adds a single object to the data store managed by this backend.
* `backend.add_bulk(model, obj_list)`
  Adds multiple objects of the same model to the data store managed by this backend.
* `backend.delete(obj)`
  Deletes a single object from the data store managed by this backend.
* `backend.search(query, model_or_queryset, fields=None, operator=None, order_by_relevance=True)`
  Performs a whole-word search.
* `backend.autocomplete(query, model_or_queryset, fields=None, operator=None, order_by_relevance=True)`
  Performs an autocomplete (partial word match) search.

## Indexes

An index manages the storage for some subset of objects in the backend's data store. A backend can work with either a single index (as the database backends do) - in which case `get_index_for_model` and `get_index_for_object` will always return the same Index instance - or multiple indexes (as with the Elasticsearch backend, which operates a separate index for each base model). Partitioning objects across indexes by any criteria other than model is not currently supported - in other words, `get_index_for_object` is just a convenience wrapper around `get_index_for_model` and must always return the same index for all instances of the same model.

All indexes are subclasses of `wagtailsearch.backends.base.BaseIndex`. In `BaseIndex` itself, all methods are null operations, so backends that do not store their own data (such as the fallback database backend, which queries the database directly) can use `BaseIndex` directly.

Indexes implement the following API:

* `index.name`
  A name for the index, assigned by the backend class. What this is used for, if anything, is backend-specific. However, if a backend manages multiple indexes, they must have distinct names (the `update_index` command relies on this).
* `index.add_model(model)`
  Performs any configuration required for this index to accept documents of the given model.
* `index.refresh()`
  Performs any housekeeping required by the index so that recently-updated data is visible to searches.
* `index.reset()`
  Resets the index to its initial state, deleting all data.
* `index.add_item(obj)`
  Adds a single object to the index.
* `index.add_items(model, items)`
  Adds multiple objects of the same model to the index.
* `index.delete_item(item)`
  Deletes a single object from the index.

Backends that manage a single index can define the attribute `index_class`; backends that manage multiple indexes should override `get_index_for_model` instead.

## Anatomy of a search query

The `search` and `autocomplete` methods of `BaseSearchBackend` delegate to the internal `_search` method, passing either `self.query_compiler_class` or `self.autocomplete_query_compiler_class` as an argument along with the existing ones passed to the public search method (`query`, `model_or_queryset`, `fields`, `operator`, `order_by_relevance`)

The `_search` method ensures that both `model` and `queryset` are defined: `queryset` being set to `model.objects.all()` if a model was passed, and `model` being set to `queryset.model` if a queryset was defined. It then implements a couple of short-circuit cases, returning an `EmptySearchResults` object if `model` is not indexed or `query` is an empty string.

If these short-circuit cases are not taken, it instantiates `query_compiler_class` passing `queryset`, `query`, `fields`, `operator` and `order_by_relevance`. It then calls `check()` on the compiler instance, allowing it to raise errors on invalid queries. If this passes, it instantiates and returns an instance of `self.results_class`, passing it the backend and query compiler objects. This resultset object emulates a Django queryset, allowing the results to be sliced and lazily performing the search only when the object is iterated / evaluated as a list, or `count()` is called on it.

## Query compilers

A query compiler object represents a search query translated into an expression that the search backend can understand, incorporating the necessary filters, ordering, and other query parameters originating from either the search query or the queryset. Query compilers are subclasses of `wagtailsearch.backends.base.BaseSearchQueryCompiler`.

The base query compiler class implements the method `check()`, which is called by `BaseSearchBackend._search` prior to returning a results object. The `check()` method verifies that the search query satisfies the following conditions:

1. All field names passed in the `fields` parameter exist as `SearchField` records on the model
2. All fields used within filters on the passed `queryset` exist as `FilterField` records on the model
3. The `order_by` clause on the passed `queryset` does not contain any expressions other than plain field names and their reversed counterparts (`"some_field"` and `"-some_field"`), unless the attribute `HANDLES_ORDER_BY_EXPRESSIONS = True` is set on the query compiler class
4. All field names within the `order_by` clause on the passed `queryset` exist as `FilterField` records on the model

Some of these checks are implemented using internal methods that backends may wish to re-use for constructing the final search query:

* The check for filters is performed by calling `self._get_filters_from_queryset(check_only=True)`, which simply returns `None` if no invalid filters are found. This in turn is implemented by calling `self._get_filters_from_where_node(self.queryset.query.where, check_only=check_only)`, a recursive method which walks a subtree of the 'where' expression. Passing `check_only=False` (the default) allows the query compiler to build a backend-specific expression object as it walks the tree; for this to work, the query compiler must define the methods `self._process_lookup(field, lookup, value)`, `self._process_match_none()` and `self._connect_filters(filters, connector, negated)` to return the appropriate value objects for different node types.
* The checks for `order_by` are performed by celling `self._get_order_by()`, which returns an iterable sequence of `(reverse, field)` tuples where `reverse` is a boolean indicating whether ordering on that field is reversed, and `field` is the `FilterField` instance.

Currently, the Elasticsearch backend makes use of these methods to construct the search query. The database backends do not, as they simply run a modified version of the passed queryset, and thus have no need to reconstruct that query expression as a new data type.

Performing the search is initiated by the search results class rather than the query compiler. The API through which the search results class and query compiler class communicate is internal to each backend, and the division of work between these classes will vary from one backend to another. In particular, the query compiler classes for the database backends implement a `search` method that is called by the search results object, while the Elasticsearch backend has the query compiler provide a `_get_es_body` method to return the query in JSON form which is then sent to Elasticsearch by the search results object.