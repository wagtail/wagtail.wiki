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