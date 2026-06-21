# FastAPI Interview Questions

FastAPI interview questions on dependency injection, Pydantic, async patterns, security, and deployment.

344 questions · 28 subtopics

Full answers and code examples: [interview-prep.coderboi.com/fastapi](https://interview-prep.coderboi.com/fastapi)  
Structured study roadmap: [interview-prep.coderboi.com/roadmap/fastapi](https://interview-prep.coderboi.com/roadmap/fastapi)

---

FastAPI has become the standard for new Python web API projects. These questions cover what engineers actually ask in interviews — not just "what is FastAPI" but the dependency injection system, async internals, and production concerns.

If you're coming from Flask, the DI system and Pydantic integration are the biggest differences. Those are also where most interview questions live.

---

## Index

**[Fundamentals](#fundamentals)** — 71 questions  
[Async Basics](#async-basics) · [Request Lifecycle](#request-lifecycle) · [Path Operations](#path-operations) · [Type Hints & FastAPI](#type-hints--fastapi) · [OpenAPI & Docs](#openapi--docs)

**[Routing](#routing)** — 53 questions  
[Path & Query Parameters](#path--query-parameters) · [Request Body](#request-body) · [Response Models](#response-models) · [Routers & Structure](#routers--structure)

**[Pydantic](#pydantic)** — 50 questions  
[Pydantic Models](#pydantic-models) · [Validators](#validators) · [Serialization](#serialization) · [Settings Management](#settings-management)

**[Dependency Injection](#dependency-injection)** — 35 questions  
[Depends Basics](#depends-basics) · [Advanced Dependencies](#advanced-dependencies) · [Lifespan & App State](#lifespan--app-state)

**[Security](#security)** — 33 questions  
[OAuth2](#oauth2) · [JWT Tokens](#jwt-tokens) · [API Keys](#api-keys)

**[Database](#database)** — 34 questions  
[SQLAlchemy (Sync)](#sqlalchemy-sync) · [Async Database](#async-database) · [Alembic Migrations](#alembic-migrations)

**[Testing](#testing)** — 34 questions  
[TestClient](#testclient) · [Async Testing](#async-testing) · [Dependency Overrides](#dependency-overrides)

**[Deployment](#deployment)** — 34 questions  
[Uvicorn & Gunicorn](#uvicorn--gunicorn) · [Middleware](#middleware) · [Background Tasks](#background-tasks)

---

## Difficulty Key

🟢 Easy — expected in every interview  ·  🟡 Medium — needs practice  ·  🔴 Hard — senior-level

---

## Fundamentals

Request lifecycle, async basics, and OpenAPI generation — understand why FastAPI builds docs automatically and what drives that.

### Async Basics

- 🟢 [What is async/await in Python and why does FastAPI use it?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-what-is-async-await)
- 🟡 [What is the difference between ASGI and WSGI?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-asgi-vs-wsgi)
- 🟡 [What is the Python event loop and how does FastAPI interact with it?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-event-loop)
- 🟢 [What is a coroutine and how is it different from a regular function?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-coroutine-vs-function)
- 🟡 [When should you use `def` vs `async def` for a FastAPI route handler?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-sync-vs-async-handler)
- 🔴 [What happens if you block the event loop in FastAPI, and how do you fix it?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-blocking-event-loop)
- 🟡 [What does `asyncio.gather()` do and when would you use it in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-asyncio-gather)
- 🔴 [What is anyio and how does it relate to FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-anyio-trio)
- 🟡 [How do you call a synchronous function from an async context without blocking?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-run-sync-in-async)
- 🟡 [Why use httpx instead of requests in a FastAPI application?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-httpx-vs-requests)
- 🟢 [What is Starlette and what does FastAPI add on top of it?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-what-is-starlette)
- 🔴 [Describe FastAPI's concurrency model end-to-end.](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-concurrency-model)
- 🟡 [What is `asyncio.create_task()` and how does it differ from `await`?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-asyncio-task)
- 🔴 [How does FastAPI/anyio determine the size of its thread pool for sync handlers?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-thread-pool-size)
- 🟡 [What is the difference between `@app.on_event("startup")` and `lifespan`?](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics#q-lifespan-startup-shutdown)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/fundamentals/async-basics)

### Request Lifecycle

- 🟡 [Walk through the lifecycle of a FastAPI HTTP request from socket to response.](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-request-lifecycle-overview)
- 🟡 [In what order does FastAPI execute multiple middleware?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-middleware-order)
- 🟢 [How does `HTTPException` work in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-http-exception)
- 🟡 [How do you add a custom exception handler in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-exception-handlers)
- 🟢 [What response does FastAPI return when request validation fails?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-request-validation-error)
- 🔴 [In what order does FastAPI resolve dependencies, and what happens if two dependencies share a sub-dependency?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-dependency-resolution-order)
- 🟡 [How does FastAPI serialize the value returned from a route handler?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-response-serialization)
- 🟡 [Where in the request lifecycle do BackgroundTasks run?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-background-task-in-lifecycle)
- 🟡 [What is `jsonable_encoder` and when do you need it?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-jsonable-encoder)
- 🟢 [How does FastAPI decide where to look for a parameter — path, query, or body?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-request-body-parsing)
- 🟢 [How do you change the default response status code in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-response-status-code)
- 🟡 [What is the difference between setting a path in `app.include_router(prefix=...)` vs the route decorator itself?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-path-vs-router-prefix)
- 🟢 [Does FastAPI treat `/items` and `/items/` as the same route?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-trailing-slash)
- 🟡 [When is the OpenAPI schema generated and can it be disabled?](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle#q-openapi-schema-generation)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/fundamentals/request-lifecycle)

### Path Operations

- 🟢 [What is a "path operation" in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-what-is-path-operation)
- 🟢 [Which HTTP methods does FastAPI support as route decorators?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-http-methods)
- 🟡 [What is an `operation_id` and why does it matter?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-operation-id)
- 🟢 [How do `tags` work in FastAPI route decorators?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-tags-and-grouping)
- 🟢 [How do you mark a route as deprecated in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-deprecated-routes)
- 🟢 [How do you document response codes and descriptions in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-response-description)
- 🟡 [How do you declare that a route can return different response models for different status codes?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-multiple-responses)
- 🟡 [Why does route order matter in FastAPI, and what is the common pitfall?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-path-order-matters)
- 🟡 [How do you constrain a path parameter to a specific type in the URL pattern?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-path-converters)
- 🟡 [What is `APIRouter` and why should you use it instead of `app` directly?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-route-include-router)
- 🟡 [How do you apply a dependency to every route in an `APIRouter`?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-include-router-dependencies)
- 🟡 [What is the effect of adding a return type annotation to a FastAPI handler?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-return-type-annotation)
- 🟢 [How do you return a 204 No Content response from FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-no-content-response)
- 🟡 [How do you define a WebSocket route in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-websocket-route)
- 🟢 [How do you serve static files in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations#q-static-files)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/fundamentals/path-operations)

### Type Hints & FastAPI

- 🟢 [Why are Python type hints central to how FastAPI works?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-why-type-hints)
- 🟢 [How do you declare an optional query parameter in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-optional-parameters)
- 🟡 [What is `Annotated` and how does FastAPI use it?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-annotated)
- 🟡 [How do you restrict a parameter to a fixed set of values using an Enum?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-enum-annotation)
- 🟡 [How do you accept a list of values from a query parameter?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-list-query-param)
- 🟢 [How do you read a request header in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-header-parameter)
- 🟢 [How do you read a cookie value in a FastAPI handler?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-cookie-parameter)
- 🟡 [How do you add validation constraints (min/max, regex) to a query parameter?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-pydantic-field-in-handler)
- 🟡 [How do you accept a single non-model value in the request body?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-body-singular-field)
- 🟡 [How do you accept form data (not JSON) in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-form-data)
- 🟡 [How do you accept a file upload in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-file-upload)
- 🟡 [How do you exclude `None` fields from a response in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-response-model-exclude-none)
- 🔴 [How do you type a route that can return one of two Pydantic models?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-union-response)
- 🔴 [How do you create a generic paginated response type in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints#q-generic-response)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/fundamentals/type-hints)

### OpenAPI & Docs

- 🟢 [How does FastAPI generate an OpenAPI schema automatically?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-openapi-auto-generation)
- 🟢 [What is the difference between Swagger UI (`/docs`) and ReDoc (`/redoc`) in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-swagger-vs-redoc)
- 🟢 [How do you disable the API docs in production?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-disable-docs-production)
- 🟡 [How do you customise the generated OpenAPI schema in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-custom-openapi)
- 🟢 [How do you add descriptions to OpenAPI tags?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-openapi-tags-metadata)
- 🟡 [How do you add Bearer token authentication to Swagger UI in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-bearer-auth-swagger)
- 🟢 [Which version of the OpenAPI specification does FastAPI generate by default?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-openapi-version)
- 🟡 [How do you add examples to the OpenAPI schema for a Pydantic model?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-schema-extra-example)
- 🟢 [How do you hide a route from the OpenAPI schema?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-path-operation-include-in-schema)
- 🔴 [What are the common strategies for API versioning in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-api-versioning-strategies)
- 🟡 [How do you document custom response headers in the OpenAPI schema?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-openapi-response-headers)
- 🔴 [What are OpenAPI callbacks and when would you define them in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-openapi-callbacks)
- 🔴 [How do you configure Swagger UI's OAuth2 settings (client ID, scopes) in FastAPI?](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs#q-swagger-ui-oauth2-config)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/fundamentals/openapi-docs)

---

## Routing

Path operations, query params, request bodies — the building blocks. Know how FastAPI parses and validates before your function runs.

### Path & Query Parameters

- 🟢 [How do you define and read a path parameter in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-path-param-basics)
- 🟢 [How do you define a required query parameter in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-query-param-basics)
- 🟢 [How do you give a query parameter a default value?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-query-param-default)
- 🟢 [How does FastAPI parse boolean query parameters?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-bool-query-param)
- 🟡 [What happens if a path parameter and a query parameter have the same name?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-path-query-same-name)
- 🟡 [What is `Path()` and when should you use it instead of a bare type annotation?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-path-helper)
- 🟡 [What extra control does `Query()` give you over a plain query parameter annotation?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-query-helper)
- 🟡 [How do you accept a list of values for the same query parameter key?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-multi-value-query)
- 🟡 [How do you use a different query string key than the Python parameter name?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-alias-parameter)
- 🟢 [How do you mark a query parameter as deprecated in the OpenAPI schema?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-deprecated-param)
- 🟡 [What numeric constraints can you apply to path and query parameters in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-numeric-constraints)
- 🟡 [What string constraints are available for query parameters?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-string-constraints)
- 🟢 [How do you hide a query parameter from the OpenAPI schema?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-exclude-from-schema)
- 🟡 [When should a resource identifier be a path parameter vs a query parameter?](https://interview-prep.coderboi.com/fastapi/routing/path-query-params#q-path-vs-query-design)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/routing/path-query-params)

### Request Body

- 🟢 [How do you declare a JSON request body in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-json-body-basics)
- 🟢 [How do you make the request body optional in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-optional-body)
- 🟡 [How does FastAPI handle nested Pydantic models in the request body?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-nested-models)
- 🟡 [How do you declare multiple Pydantic models as separate body parameters?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-multiple-body-params)
- 🟡 [How do you mix a Pydantic body model with a singular body value?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-body-singular)
- 🟡 [What happens when the client sends extra fields not defined in the Pydantic model?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-body-field-extra)
- 🟡 [How do you accept a JSON array (list) as the root of the request body?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-list-body)
- 🟡 [How do you accept HTML form data instead of JSON in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-form-data-body)
- 🟡 [How do you accept a file alongside form fields in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-file-upload-body)
- 🟢 [What does a FastAPI body validation error response look like?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-body-validation-error-format)
- 🟢 [What Content-Type header does FastAPI expect for JSON body requests?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-content-type-requirement)
- 🔴 [How do you read the raw request body bytes in FastAPI without Pydantic parsing?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-raw-request-body)
- 🔴 [How do you enforce a maximum request body size in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/request-body#q-body-max-size)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/routing/request-body)

### Response Models

- 🟢 [What does `response_model` do in a FastAPI route decorator?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-response-model-basics)
- 🟡 [What is the difference between `response_model=` and a return type annotation?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-response-model-vs-return-annotation)
- 🟢 [How do you omit `None` fields from a FastAPI JSON response?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-exclude-none)
- 🟡 [What is `response_model_exclude_unset` and when is it useful?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-exclude-unset)
- 🟡 [How do you always exclude specific fields from the response without a separate output model?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-response-model-exclude)
- 🟡 [When should you return `JSONResponse` directly instead of a dict or Pydantic model?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-json-response)
- 🟡 [What response classes does FastAPI/Starlette provide and when do you use each?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-response-classes)
- 🟡 [How do you use `ORJSONResponse` for faster JSON serialisation in FastAPI?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-orjson-response)
- 🔴 [How do you stream a large response in FastAPI without loading it all into memory?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-streaming-response)
- 🟢 [How do you issue a redirect from a FastAPI route?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-redirect-response)
- 🟡 [How do you include only specific fields in the response (whitelist instead of blacklist)?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-response-model-include)
- 🟡 [How do you add custom headers to a FastAPI response?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-custom-response-headers)
- 🟡 [How does a route return a response immediately while also scheduling a background task?](https://interview-prep.coderboi.com/fastapi/routing/response-models#q-background-tasks-response)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/routing/response-models)

### Routers & Structure

- 🟢 [What is `APIRouter` and why use it instead of the `app` object directly?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-apirouter-basics)
- 🟢 [What do `prefix` and `tags` do in `include_router`?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-prefix-tags)
- 🟡 [How do you apply a dependency to every route in a router?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-router-dependencies)
- 🟡 [How do you nest one `APIRouter` inside another?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-nested-routers)
- 🟡 [Can you set a default `response_model` or `status_code` at the router level?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-router-response-model)
- 🟡 [How do you add common error responses to every route in a router?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-include-router-responses)
- 🔴 [What is the difference between `app.include_router()` and `app.mount()`?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-mount-sub-application)
- 🟡 [What is the recommended file structure for a large FastAPI application?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-large-app-structure)
- 🔴 [Can `APIRouter` have its own lifespan events?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-router-lifespan)
- 🟢 [How do you set a default response class for all routes in a router?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-router-override-response-class)
- 🟡 [How do you test an `APIRouter` independently without instantiating the full `FastAPI` app?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-testing-router-independently)
- 🟡 [How do you conditionally include a router (e.g., only in development)?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-conditional-router)
- 🟢 [How do you add a global `/api` prefix to all FastAPI routes?](https://interview-prep.coderboi.com/fastapi/routing/routers#q-api-prefix-global)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/routing/routers)

---

## Pydantic

Pydantic v2 is a significant shift from v1. Know validators, model serialization, and how Settings management works with environment variables.

### Pydantic Models

- 🟢 [What is Pydantic's `BaseModel` and why does FastAPI rely on it?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-basemodel-basics)
- 🟢 [How do you add metadata (description, example, constraints) to a Pydantic field?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-field-defaults)
- 🟢 [How do you mark a Pydantic field as required vs optional?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-required-vs-optional)
- 🟡 [What is a field alias in Pydantic and when would you use it?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-field-alias)
- 🟡 [How does Pydantic model inheritance work and what are its use cases in FastAPI?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-model-inheritance)
- 🟡 [What is `model_config` in Pydantic v2 and what can you configure with it?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-model-config)
- 🟡 [What is `from_attributes=True` (formerly `orm_mode`) and why is it needed?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-orm-mode)
- 🟡 [How do you add a computed (read-only) field to a Pydantic model?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-computed-field)
- 🟢 [What is `model_validate()` and how does it differ from calling the constructor?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-model-validate)
- 🟢 [What does `model_dump()` return and what options does it accept?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-model-dump)
- 🟡 [How do you get the JSON Schema for a Pydantic model?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-model-json-schema)
- 🟡 [What are the key differences between Pydantic v1 and v2 that affect FastAPI code?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-pydantic-v1-vs-v2)
- 🔴 [What is a discriminated union in Pydantic and when is it useful in FastAPI?](https://interview-prep.coderboi.com/fastapi/pydantic/models#q-discriminated-union)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/pydantic/models)

### Validators

- 🟡 [How do you write a custom field validator in Pydantic v2?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-field-validator-basics)
- 🟡 [What are the `before`, `after`, `wrap` and `plain` modes for `@field_validator`?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-field-validator-modes)
- 🟡 [How do you validate multiple fields with a single `@field_validator`?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-multiple-fields-validator)
- 🟡 [What is `@model_validator` and when do you need it instead of `@field_validator`?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-model-validator)
- 🔴 [When would you use `@model_validator(mode="before")` and what does it receive?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-model-validator-before)
- 🔴 [How do you create a custom Pydantic type with its own validation logic?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-custom-type)
- 🟡 [What does a `ValidationError` from Pydantic look like and how do you access its details?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-pydantic-error-structure)
- 🔴 [What is strict mode in Pydantic v2 and when would you enable it?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-pydantic-strict-mode)
- 🟡 [How do you skip a validator when the field value is `None`?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-validator-skip-on-none)
- 🟢 [Must a Pydantic field validator return a value?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-validator-return-value)
- 🟡 [What is `BeforeValidator` / `AfterValidator` in Pydantic v2 `Annotated` style?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-before-validator-annotated)
- 🔴 [How do you validate that two related request models are consistent with each other in FastAPI?](https://interview-prep.coderboi.com/fastapi/pydantic/validation#q-cross-model-validation)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/pydantic/validation)

### Serialization

- 🟢 [How do you convert a Pydantic model to a Python dict?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-model-dump-basics)
- 🟢 [What does `model_dump_json()` do and when should you use it over `model_dump()`?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-model-dump-json)
- 🟡 [How do you use aliases during serialisation (output) in Pydantic v2?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-serialisation-alias)
- 🟡 [How do you customise how a specific field is serialised with `@field_serializer`?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-field-serializer)
- 🔴 [What is `@model_serializer` and when would you use it?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-model-serializer)
- 🟡 [Why is `exclude_unset=True` important for PATCH endpoints?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-exclude-unset-serialisation)
- 🟡 [How do you configure Pydantic to encode custom types (like Decimal or UUID) to JSON?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-json-encoders)
- 🟡 [What is the exact serialisation flow when FastAPI returns a Pydantic model?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-response-model-serialisation-flow)
- 🟡 [How does Pydantic handle serialisation of nested models?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-nested-serialisation)
- 🟢 [How do you serialise a list of Pydantic models to JSON?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-list-serialisation)
- 🟡 [How do you create a modified copy of a Pydantic model without mutating the original?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-model-copy-update)
- 🟢 [How does Pydantic serialise Python Enum values?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-serialise-enum)
- 🔴 [How do you customise the JSON Schema generated for a Pydantic model?](https://interview-prep.coderboi.com/fastapi/pydantic/serialization#q-custom-json-schema)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/pydantic/serialization)

### Settings Management

- 🟢 [What is `BaseSettings` and why use it for FastAPI configuration?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-basesettings-basics)
- 🟢 [How do you load configuration from a `.env` file with `BaseSettings`?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-env-file)
- 🟡 [How do you avoid re-reading environment variables on every request in FastAPI?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-lru-cache-settings)
- 🟢 [Are `BaseSettings` environment variable names case-sensitive?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-settings-case-sensitivity)
- 🟡 [How do you organise complex settings into nested groups with `BaseSettings`?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-nested-settings)
- 🟡 [How do you load secrets from files (e.g., Docker secrets) with `BaseSettings`?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-secrets-directory)
- 🟡 [How do you override settings values in tests?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-settings-override-in-tests)
- 🟡 [Can you add validators to `BaseSettings` fields?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-settings-validators)
- 🟡 [What is the singleton pattern for settings in FastAPI and what is the risk of using a module-level instance?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-settings-singleton-pattern)
- 🟢 [What Python types work well with `BaseSettings` for environment variables?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-settings-field-types)
- 🟢 [How do you support different settings for development, staging and production?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-settings-multiple-envs)
- 🟢 [Is `BaseSettings` included in Pydantic itself and what do you need to install?](https://interview-prep.coderboi.com/fastapi/pydantic/settings#q-pydantic-settings-install)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/pydantic/settings)

---

## Dependency Injection

The DI system is what makes FastAPI different from Flask. Depends(), sub-dependencies, dependency caching, and class-based deps are all fair game.

### Depends Basics

- 🟢 [What is `Depends()` in FastAPI and why is it useful?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-depends-basics)
- 🟢 [Can a dependency function accept its own parameters (path, query, headers)?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-dependency-parameters)
- 🟡 [Can a dependency depend on another dependency (sub-dependencies)?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-sub-dependencies)
- 🟡 [If two dependencies declare `Depends(get_db)`, how many times is `get_db` called?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-dependency-caching)
- 🟡 [How do you create a class-based dependency in FastAPI?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-class-based-dep)
- 🟡 [Can a callable object instance be used as a FastAPI dependency?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-callable-instance-dep)
- 🟢 [What is the `Depends()` shorthand and when can you use it?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-depends-shorthand)
- 🟡 [How do you apply a dependency to a route without using its return value?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-path-operation-dependencies)
- 🟡 [How do you apply a dependency globally to every route in the app?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-global-dependencies)
- 🟢 [What types can a dependency function return?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-dependency-return-type)
- 🟡 [What happens if a dependency raises an `HTTPException`?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-dependency-exception)
- 🟡 [How do you override a dependency in tests?](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics#q-testing-dependency-override)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/dependency-injection/depends-basics)

### Advanced Dependencies

- 🟡 [What is a yield dependency in FastAPI and what problem does it solve?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-yield-dependency)
- 🟡 [How do you write an async yield dependency?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-async-yield-dep)
- 🔴 [What happens in a yield dependency if the handler raises an exception?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-yield-dep-exception)
- 🔴 [What happens when multiple yield dependencies are active in the same request?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-multiple-yield-deps)
- 🔴 [Can a yield dependency's teardown access the response or run background tasks?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-background-task-yield-dep)
- 🟡 [When should you use middleware vs a dependency for cross-cutting concerns?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-middleware-vs-dependency)
- 🟡 [How do you create a parameterised dependency (different instances with different config)?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-parametrised-dep)
- 🟡 [How do you turn an existing async context manager into a FastAPI dependency?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-context-manager-dep)
- 🔴 [Is dependency caching per-request or across requests?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-dep-caching-across-requests)
- 🔴 [In what order do global dependencies, middleware, and router dependencies execute?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-dep-vs-middleware-order)
- 🟡 [How do FastAPI security utilities (`OAuth2PasswordBearer`, `HTTPBearer`) relate to `Depends()`?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-dep-security-scheme)
- 🟢 [How do you access the raw `Request` object inside a FastAPI dependency?](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps#q-dep-inject-request)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/dependency-injection/advanced-deps)

### Lifespan & App State

- 🟢 [What is the `lifespan` parameter in FastAPI and what does it replace?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-lifespan-basics)
- 🟢 [Why are `@app.on_event("startup")` decorators deprecated and what should you use instead?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-on-event-deprecated)
- 🟡 [How do you share objects (DB pool, HTTP client) across all requests in FastAPI?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-app-state)
- 🟡 [Show the standard pattern for initialising an async SQLAlchemy engine in lifespan.](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-lifespan-with-db)
- 🔴 [How do you compose multiple startup/shutdown concerns without one giant lifespan function?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-composing-lifespans)
- 🟡 [How do you access `app.state` from inside a dependency or middleware?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-lifespan-state-access)
- 🔴 [How do you test lifespan events in FastAPI?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-lifespan-testing)
- 🔴 [What happens if an exception is raised during startup in the `lifespan` function?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-lifespan-exception-handling)
- 🟡 [Can `APIRouter` have its own lifespan?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-router-vs-app-lifespan)
- 🟡 [How do you run a background task continuously from application startup?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-background-startup)
- 🟢 [What is `request.state` and how does it differ from `app.state`?](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan#q-request-state)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/dependency-injection/lifespan)

---

## Security

OAuth2 with JWT is the standard pattern. Know the flow end-to-end, not just which decorators to add.

### OAuth2

- 🟡 [What is `OAuth2PasswordBearer` in FastAPI and what does it do?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-oauth2-password-bearer)
- 🟡 [How do you implement the `/token` endpoint for the OAuth2 password flow in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-token-endpoint)
- 🟡 [How do you hash and verify passwords securely in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-password-hashing)
- 🟡 [Show the standard pattern for a `get_current_user` dependency in FastAPI.](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-get-current-user-dep)
- 🔴 [How do you implement OAuth2 scopes in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-oauth2-scopes)
- 🟢 [How do you block inactive or disabled users from accessing protected routes?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-inactive-user)
- 🔴 [How would you implement refresh tokens in a FastAPI application?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-refresh-token)
- 🔴 [How do you implement logout / token revocation for JWT-based auth in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-logout-token-revocation)
- 🟢 [Why does the OAuth2 `/token` endpoint accept form data instead of JSON?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-oauth2-form-vs-json)
- 🔴 [How do you implement cookie-based authentication in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-cookie-auth)
- 🔴 [How would you add TOTP two-factor authentication to a FastAPI app?](https://interview-prep.coderboi.com/fastapi/security/oauth2#q-two-factor-auth)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/security/oauth2)

### JWT Tokens

- 🟢 [What is a JWT and what are its three parts?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-what-is-jwt)
- 🟡 [How do you encode and decode a JWT in a FastAPI app?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-encode-decode-jwt)
- 🟡 [How does JWT expiry work and how does FastAPI check it?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-jwt-expiry)
- 🟡 [What standard JWT claims should you include and what do they mean?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-jwt-claims)
- 🔴 [What is the difference between HS256 and RS256 JWT signing and when do you use each?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-hs256-vs-rs256)
- 🔴 [What is the JWT algorithm confusion attack and how does FastAPI prevent it?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-algorithm-confusion)
- 🔴 [What is the JWT "none" algorithm attack?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-jwt-none-attack)
- 🟡 [Where should JWTs be stored on the client side, and what are the security trade-offs?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-jwt-storage)
- 🔴 [What is refresh token rotation and why is it more secure than long-lived access tokens?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-token-rotation)
- 🔴 [How do you decode a JWT payload without verifying the signature, and when is this safe?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-jwt-decode-without-verify)
- 🟢 [What are the practical size limits for JWT tokens and how do they affect HTTP?](https://interview-prep.coderboi.com/fastapi/security/jwt#q-jwt-size)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/security/jwt)

### API Keys

- 🟢 [How do you implement API key authentication via a header in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-api-key-header)
- 🟢 [How do you accept an API key as a query parameter in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-api-key-query)
- 🟢 [How do you use `APIKeyCookie` for session-based authentication?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-api-key-cookie)
- 🔴 [How do you support multiple authentication methods (header key or Bearer token) on the same endpoint?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-multiple-auth-schemes)
- 🟡 [Why must FastAPI APIs run over HTTPS and how do you enforce it?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-https-tls)
- 🟡 [What is CORS and how do you configure it in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-cors)
- 🔴 [When is CSRF protection needed in a FastAPI application and how do you implement it?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-csrf-protection)
- 🟡 [How do you implement rate limiting in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-rate-limiting)
- 🟡 [How do you prevent API keys and tokens from appearing in FastAPI logs?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-sensitive-data-in-logs)
- 🟡 [What does `TrustedHostMiddleware` do in FastAPI?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-trusted-hosts-middleware)
- 🟡 [How does FastAPI/Pydantic help prevent SQL injection, and what should you still watch out for?](https://interview-prep.coderboi.com/fastapi/security/api-keys#q-sql-injection-prevention)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/security/api-keys)

---

## Database

Async SQLAlchemy with FastAPI has specific patterns. Know session management via dependencies and how Alembic migrations fit in.

### SQLAlchemy (Sync)

- 🟢 [How do you set up SQLAlchemy with FastAPI for synchronous use?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-sqlalchemy-setup)
- 🟢 [How do you define a SQLAlchemy ORM model and map it to a Pydantic response model?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-orm-model)
- 🟡 [When should you call `db.commit()` and `db.rollback()` in a FastAPI route?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-session-commit-rollback)
- 🟡 [What are the main SQLAlchemy query patterns used in FastAPI routes?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-querying-patterns)
- 🟡 [How do you handle SQLAlchemy relationships in FastAPI responses?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-relationships)
- 🔴 [What is the N+1 query problem and how do you avoid it in FastAPI?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-n-plus-one)
- 🟡 [What is the correct scope for a SQLAlchemy session in FastAPI?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-db-session-scope)
- 🟡 [What is the recommended project structure for SQLAlchemy + FastAPI?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-sqlalchemy-fastapi-pattern)
- 🔴 [How does SQLAlchemy's connection pool interact with a multi-worker FastAPI deployment?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-connection-pool)
- 🟢 [How do you create database tables from SQLAlchemy models in FastAPI?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-create-tables)
- 🟡 [How do you implement soft deletes in a SQLAlchemy + FastAPI application?](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy#q-soft-delete)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/database/sqlalchemy)

### Async Database

- 🟡 [Why use async database drivers with FastAPI instead of sync SQLAlchemy?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-why-async-db)
- 🟡 [How do you set up an async SQLAlchemy engine and session for FastAPI?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-async-engine-setup)
- 🟡 [How do you write the `get_async_db` dependency for async SQLAlchemy?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-async-get-db)
- 🟡 [What are the key async query patterns with SQLAlchemy async?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-async-query-patterns)
- 🔴 [How do you load SQLAlchemy relationships in async code?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-async-relationships)
- 🟡 [What async PostgreSQL drivers work with SQLAlchemy and FastAPI?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-asyncpg-vs-psycopg3)
- 🟢 [How do you use SQLite with async FastAPI (e.g., for testing)?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-aiosqlite)
- 🔴 [What is `async_scoped_session` and when would you use it?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-async-session-scoping)
- 🔴 [How do you run synchronous SQLAlchemy operations inside an async context?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-run-sync-in-async-db)
- 🔴 [How does the async SQLAlchemy connection pool behave with multiple Uvicorn workers?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-connection-pool-async)
- 🔴 [How do you manage database transactions explicitly in async SQLAlchemy?](https://interview-prep.coderboi.com/fastapi/database/async-db#q-transactions-async)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/database/async-db)

### Alembic Migrations

- 🟢 [What is Alembic and why do you use it with FastAPI instead of `create_all`?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-what-is-alembic)
- 🟢 [How do you initialise Alembic in a FastAPI project?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-alembic-init)
- 🟡 [What changes do you make to `alembic/env.py` to support autogenerate?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-alembic-env-py)
- 🟢 [How do you auto-generate a migration script with Alembic?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-autogenerate-migration)
- 🟢 [How do you apply and roll back Alembic migrations?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-upgrade-downgrade)
- 🔴 [How do you configure Alembic to run async migrations (asyncpg)?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-alembic-async)
- 🔴 [What is the best practice for running Alembic migrations in production?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-migration-in-production)
- 🔴 [How do you write a data migration in Alembic (not just schema changes)?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-data-migration)
- 🔴 [What is a merge migration in Alembic and when do you need one?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-multiple-heads)
- 🟢 [What is the `alembic_version` table and what does it contain?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-alembic-version-table)
- 🟡 [What does `alembic stamp` do and when would you use it?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-alembic-stamp)
- 🟡 [How do you test Alembic migrations in a CI pipeline?](https://interview-prep.coderboi.com/fastapi/database/migrations#q-migration-testing)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/database/migrations)

---

## Testing

TestClient for sync testing, AsyncClient for async routes — and dependency_overrides for isolating DB and auth in tests.

### TestClient

- 🟢 [What is `TestClient` in FastAPI and how do you use it?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-testclient-basics)
- 🟡 [How do you ensure lifespan events (startup/shutdown) run in tests?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-testclient-lifespan)
- 🟢 [How do you set up a pytest fixture for a FastAPI `TestClient`?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-pytest-fixture-client)
- 🟢 [How do you send a JSON body in a TestClient POST request?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-json-body-test)
- 🟢 [How do you send custom headers (e.g., Authorization) in TestClient?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-headers-test)
- 🟢 [How do you test query parameters with TestClient?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-query-params-test)
- 🟡 [How do you send cookies and test cookie-based auth with TestClient?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-cookies-test)
- 🟢 [How do you test form data submission with TestClient?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-form-data-test)
- 🟡 [How do you test that FastAPI returns 422 for invalid input?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-assert-validation-error)
- 🟡 [What is `raise_server_exceptions` and when should you disable it?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-raise-on-server-error)
- 🟢 [Does TestClient follow redirects by default and how do you control this?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-test-redirect-follow)
- 🟡 [How do you replace a database dependency with an in-memory fake in tests?](https://interview-prep.coderboi.com/fastapi/testing/test-client#q-dependency-override-test)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/testing/test-client)

### Async Testing

- 🟡 [Why do you need special handling for async tests in FastAPI?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-why-async-tests)
- 🟡 [How do you configure `pytest-anyio` for FastAPI async tests?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-pytest-anyio-setup)
- 🟡 [How do you use `httpx.AsyncClient` to test a FastAPI app?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-async-client)
- 🟡 [How do you add auth headers to an `httpx.AsyncClient` for multiple test requests?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-async-client-auth)
- 🔴 [How do you create an async database fixture for FastAPI integration tests?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-async-db-fixture)
- 🔴 [How do you test WebSocket endpoints in FastAPI?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-websocket-testing)
- 🔴 [What is event loop scope in pytest-asyncio/anyio and why does it matter?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-event-loop-scope)
- 🔴 [Can FastAPI tests run on Trio instead of asyncio?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-trio-backend)
- 🟡 [How do you mock an async function dependency in a FastAPI test?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-mock-async-service)
- 🔴 [How do you test that a BackgroundTask was scheduled and optionally verify it ran?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-testing-background-tasks)
- 🟡 [How do you test the exact JSON shape of a FastAPI response (snapshot testing)?](https://interview-prep.coderboi.com/fastapi/testing/async-testing#q-snapshot-testing)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/testing/async-testing)

### Dependency Overrides

- 🟢 [What is `app.dependency_overrides` and how do you use it in tests?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-dependency-overrides-basics)
- 🟡 [How do you ensure dependency overrides don't leak between tests?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-cleanup-overrides)
- 🟢 [Does the override function need the same signature as the original dependency?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-override-return-value)
- 🟡 [How do you override `BaseSettings` in tests using dependency overrides?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-override-with-settings)
- 🟡 [Show the standard pattern for replacing the DB session dependency in tests.](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-override-db-session)
- 🟡 [How do you mock an external HTTP API call injected as a dependency?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-override-external-api)
- 🔴 [How do you override only part of a dependency chain (one level deep)?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-partial-override)
- 🟡 [How do you override a class-based dependency in FastAPI tests?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-class-dep-override)
- 🟡 [How do you apply a dependency override to only one test without affecting others?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-override-scope-per-test)
- 🔴 [How do you verify that a dependency was called with specific arguments in a test?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-verify-dep-called)
- 🔴 [Can you use a yield function as a dependency override?](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides#q-dependency-override-with-yield)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/testing/dependency-overrides)

---

## Deployment

Uvicorn vs Gunicorn, middleware, and background tasks — the production concerns that come up in senior interviews.

### Uvicorn & Gunicorn

- 🟢 [What is Uvicorn and why is it the recommended server for FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-uvicorn-basics)
- 🟡 [Why combine Gunicorn with Uvicorn workers and how do you configure it?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-gunicorn-uvicorn-workers)
- 🟡 [How many workers should you run per server for a FastAPI app?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-worker-count)
- 🟡 [What is the difference between concurrency and parallelism in the context of FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-concurrency-vs-parallelism)
- 🟢 [How do you enable hot reload in Uvicorn for development?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-reload-dev)
- 🟡 [What is the recommended Dockerfile structure for a FastAPI application?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-docker-fastapi)
- 🟢 [How do you add a health check endpoint in FastAPI for container orchestration?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-health-check)
- 🔴 [How does FastAPI/Uvicorn handle graceful shutdown?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-graceful-shutdown)
- 🟢 [How do you pass environment variables to a FastAPI app running in Docker?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-environment-variables-uvicorn)
- 🔴 [How do you serve multiple FastAPI apps from a single Uvicorn process?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-multiple-apps-mount)
- 🟡 [How do you run Uvicorn with SSL/TLS in development?](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn#q-ssl-tls-uvicorn)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/deployment/uvicorn-gunicorn)

### Middleware

- 🟢 [What is middleware in FastAPI and how does it wrap requests?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-middleware-basics)
- 🟡 [What order does middleware execute in FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-middleware-order)
- 🟡 [How do you configure CORS middleware in FastAPI and what are the critical settings?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-cors-middleware)
- 🟢 [How do you enable GZip compression for FastAPI responses?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-gzip-middleware)
- 🟢 [What does `TrustedHostMiddleware` do and why is it important?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-trusted-host-middleware)
- 🟢 [How do you redirect all HTTP traffic to HTTPS in FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-https-redirect)
- 🟡 [What is `BaseHTTPMiddleware` and what is its performance trade-off?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-base-http-middleware)
- 🔴 [Can middleware catch exceptions raised by route handlers?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-middleware-exception-handling)
- 🟡 [How do you implement a request ID middleware for distributed tracing?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-request-id-middleware)
- 🟡 [How do you add server-side sessions to FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-session-middleware)
- 🔴 [How do you implement rate limiting as middleware in FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-rate-limit-middleware)
- 🟡 [Should authentication be done in middleware or as a dependency?](https://interview-prep.coderboi.com/fastapi/deployment/middleware#q-middleware-vs-dependency-auth)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/deployment/middleware)

### Background Tasks

- 🟢 [What are `BackgroundTasks` in FastAPI and how do you use them?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-background-tasks-basics)
- 🟡 [Can background tasks in FastAPI be async functions?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-async-background-task)
- 🟡 [In what order do multiple `BackgroundTasks` run?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-background-task-ordering)
- 🟡 [What happens if a background task raises an exception in FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-background-task-error-handling)
- 🟡 [When should you use `BackgroundTasks` vs a proper task queue like Celery?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-background-task-vs-queue)
- 🔴 [How do you integrate Celery with a FastAPI application?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-celery-fastapi)
- 🔴 [What is ARQ and why might you prefer it over Celery for a FastAPI app?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-arq-fastapi)
- 🔴 [How do you use a database session inside a FastAPI background task?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-background-task-db-session)
- 🔴 [How do you run a periodic/scheduled task in FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-periodic-tasks)
- 🟡 [How do you return a task ID and let clients poll for the result in FastAPI?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-task-result)
- 🔴 [What is a common memory leak pattern with FastAPI background tasks?](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks#q-background-task-memory-leak)

[Full answers with code examples →](https://interview-prep.coderboi.com/fastapi/deployment/background-tasks)

---

## How to Use This

Use the checkboxes as a study tracker — go through each section, click the link to read the full answer, then come back and tick it off. The full answers include:

- A clear written explanation
- A working code example with inline comments
- A "Rule of thumb" line you can actually say out loud in an interview

Full site: [interview-prep.coderboi.com/fastapi](https://interview-prep.coderboi.com/fastapi)
