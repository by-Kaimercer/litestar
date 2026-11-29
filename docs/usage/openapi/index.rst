OpenAPI
=======

Litestar has first class OpenAPI support offering the following features:

- Automatic `OpenAPI 3.1.0 Schema <https://spec.openapis.org/oas/v3.1.0>`_ generation, which is available as both YAML
  and JSON.
- Builtin support for static documentation site generation using several different libraries.
- Full configuration using pre-defined type-safe dataclasses.

Accessing the Raw OpenAPI Specification
---------------------------------------

Litestar automatically serves the generated OpenAPI specification in both JSON and YAML format at the path ``<openapi_path>/openapi.json`` and ``<openapi_path>/openapi.yaml`` (or ``.yml``). By default, ``openapi_path`` is ``/schema``, so the spec is available at ``/schema/openapi.json`` and ``/schema/openapi.yaml``.

You can change the base path by setting the :attr:`OpenAPIConfig.path` attribute (see :doc:`schema_generation` for more details).

Note that the file extensions ``.json`` and ``.yaml`` (or ``.yml``) are both supported.

Litestar includes a complete implementation of the `latest version of the OpenAPI specification <https://spec.openapis.org/oas/latest.html>`_
using Python dataclasses. This implementation is used as a basis for generating OpenAPI specs,
supporting :func:`~dataclasses.dataclass`, :class:`~typing.TypedDict`,
as well as Pydantic and msgspec models, and any 3rd party entities
for which a :ref:`plugin <plugins>` is implemented.

This is also highly configurable - and users can customize the OpenAPI spec in a variety of ways - ranging from passing
configuration globally to setting
:ref:`specific kwargs on route <usage/openapi/schema_generation:Configuring schema generation on a route handler>`
handler decorators.

Default OpenAPI Files
---------------------

When OpenAPI is enabled (which is the default), Litestar automatically serves the following endpoints:

- ``/schema/openapi.json`` — OpenAPI 3.1.0 schema in JSON format
- ``/schema/openapi.yaml`` — OpenAPI 3.1.0 schema in YAML format (requires ``PyYAML``, installed via ``litestar[yaml]`` extra)
- ``/schema/openapi.yml`` — Alias for ``/schema/openapi.yaml``

The base path ``/schema`` can be customized via the ``OpenAPIConfig.path`` attribute.

In addition to the raw schema files, the following UI endpoints are served by default (with ``ScalarRenderPlugin`` as the default):

- ``/scalar`` — Scalar API reference documentation
- ``/redoc`` — ReDoc documentation (when ``RedocRenderPlugin`` is added)
- ``/elements`` — Stoplight Elements documentation (when ``StoplightRenderPlugin`` is added)
- ``/swagger`` — Swagger UI documentation (when ``SwaggerRenderPlugin`` is added)

Each UI plugin can be configured with a custom path. See :doc:`ui_plugins` for details.

.. toctree::

    schema_generation
    ui_plugins