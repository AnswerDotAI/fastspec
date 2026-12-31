# Release notes

<!-- do not remove -->

## 0.2.21

### New Features

- Unify `OpenAPIClient` on `AsyncTransport`, add `_PreparedRequest`, and add sequential `op.pages()` pagination ([#57](https://github.com/AnswerDotAI/fastspec/pull/57)), thanks to [@jph00](https://github.com/jph00)


## 0.2.20

### New Features

- Send JSON and named files in multipart requests and render operation help on demand ([#56](https://github.com/AnswerDotAI/fastspec/pull/56)), thanks to [@jph00](https://github.com/jph00)


## 0.2.19

### Bug Fixes

- Require every path parameter, including those omitted from the schema ([#55](https://github.com/AnswerDotAI/fastspec/pull/55)), thanks to [@jph00](https://github.com/jph00)


## 0.2.18

### Bug Fixes

- Report GraphQL introspection errors before saving a schema ([#54](https://github.com/AnswerDotAI/fastspec/pull/54)), thanks to [@jph00](https://github.com/jph00)


## 0.2.17

### New Features

- Use Fastcore's signature-based API documentation ([#53](https://github.com/AnswerDotAI/fastspec/pull/53)), thanks to [@jph00](https://github.com/jph00)


## 0.2.16

### Bug Fixes

- Honor operation overrides and path parameter names ([#52](https://github.com/AnswerDotAI/fastspec/pull/52)), thanks to [@jph00](https://github.com/jph00)


## 0.2.15

### New Features

- Add Unix domain socket support to OpenAPIClient ([#51](https://github.com/AnswerDotAI/fastspec/pull/51)), thanks to [@jph00](https://github.com/jph00)


## 0.2.14

### New Features

- Separate generated API documentation from notebook display ([#50](https://github.com/AnswerDotAI/fastspec/pull/50)), thanks to [@jph00](https://github.com/jph00)


## 0.2.13

### New Features

- show auto-generated ([#49](https://github.com/AnswerDotAI/fastspec/issues/49))


## 0.2.12

### New Features

- Add `op_cls` parameter and `_repr_markdown_` to OpenAPIClient ([#48](https://github.com/AnswerDotAI/fastspec/pull/48)), thanks to [@jph00](https://github.com/jph00)


## 0.2.11

### New Features

- Fix multiple file uploads in fastspec ([#46](https://github.com/AnswerDotAI/fastspec/pull/46)), thanks to [@dienhoa](https://github.com/dienhoa)


## 0.2.10

### Bugs Squashed

- Check property value is a dict before accessing description in `_schema_props_required` ([#45](https://github.com/AnswerDotAI/fastspec/issues/45))


## 0.2.9

### New Features

- Handle intermediate lists in gql `_unwrap` and import APIError in oapi ([#44](https://github.com/AnswerDotAI/fastspec/issues/44))

### Bugs Squashed

- Open resumable upload sessions with the method's own HTTP verb ([#43](https://github.com/AnswerDotAI/fastspec/pull/43)), thanks to [@RensDimmendaal](https://github.com/RensDimmendaal)


## 0.2.8

### New Features

- Support OpenAPI 3.1 binary contentMediaType file params and send Path uploads as multipart tuples ([#42](https://github.com/AnswerDotAI/fastspec/pull/42)), thanks to [@ncoop57](https://github.com/ncoop57)


## 0.2.7

### New Features

- Normalize boolean schemas in `_resolve_obj`: true becomes {} and false becomes {not: {}} ([#41](https://github.com/AnswerDotAI/fastspec/issues/41))


## 0.2.6

### New Features

- OpFunc raises TypeError for unexpected keyword arguments and omits None-valued query parameters ([#40](https://github.com/AnswerDotAI/fastspec/issues/40))
- Support Google Discovery `mediaUpload` endpoints in generated clients ([#8](https://github.com/AnswerDotAI/fastspec/issues/8))


## 0.2.5

### New Features

- Rewrite gql and spec module prose and docstrings ([#39](https://github.com/AnswerDotAI/fastspec/issues/39))
- Improve OpFunc docs and reprs, honor UNSET in defaults across all param locations, simplify error context, and handle null mutationType ([#38](https://github.com/AnswerDotAI/fastspec/issues/38))
- Improve media type detection for resumable uploads ([#37](https://github.com/AnswerDotAI/fastspec/pull/37)), thanks to [@ncoop57](https://github.com/ncoop57)


## 0.2.4

### New Features

- Move errors to fasttransport, and remove FastSpecError and SpecError ([#36](https://github.com/AnswerDotAI/fastspec/pull/36)), thanks to [@jph00](https://github.com/jph00)
- Add `op_func` to create detached OpFunc as a delegates target so wrappers inherit spec op signatures and docs ([#35](https://github.com/AnswerDotAI/fastspec/issues/35))
- Show request body examples in docs ([#30](https://github.com/AnswerDotAI/fastspec/pull/30)), thanks to [@kafkasl](https://github.com/kafkasl)


## 0.2.3

### New Features

- Support bytes and NoneType in param type serialization round-trip ([#29](https://github.com/AnswerDotAI/fastspec/issues/29))


## 0.2.2

### New Features

- Add response to APIError, support `body_` kwarg override, and allow custom transport and `base_url` in OpenAPIClient ([#28](https://github.com/AnswerDotAI/fastspec/issues/28))


## 0.2.1

### New Features

- Move transport and SSE into external fasttransport package, switch httpx to httpx2, and rename `json_data` param to json ([#27](https://github.com/AnswerDotAI/fastspec/issues/27))


## 0.2.0

### Breaking Changes

- Rename oapi control kwargs to trailing-underscore form (`headers_`, `query_`, `raw_`), drop `_body` passthrough ([#26](https://github.com/AnswerDotAI/fastspec/issues/26))


## 0.1.7

### New Features

- Add chunked parallel batching and paged() cursor iteration for Relay connections to GqlClient ([#25](https://github.com/AnswerDotAI/fastspec/issues/25))
- Add fastspec.gql: GraphQL client with distilled schema specs, attribute-chained queries, and batched requests ([#24](https://github.com/AnswerDotAI/fastspec/issues/24))


## 0.1.6

### New Features

- Fix OpFunc.`_bind` to skip params covered by client defaults when binding positional args, and raise TypeError on too many ([#23](https://github.com/AnswerDotAI/fastspec/issues/23))


## 0.1.4

### New Features

- Move API surface helpers (snake, `sanitized_params`, `mk_sig`, `mk_doc`, OpGroup, group building, `full_docs`) to fastcore.apisurface ([#21](https://github.com/AnswerDotAI/fastspec/issues/21))
- Include raw field in APIError string representation ([#19](https://github.com/AnswerDotAI/fastspec/pull/19)), thanks to [@kafkasl](https://github.com/kafkasl)

### Bugs Squashed

- Fix `_schema_py_type` for OpenAPI 3.1 nullable type lists ([#18](https://github.com/AnswerDotAI/fastspec/pull/18)), thanks to [@kafkasl](https://github.com/kafkasl)


## 0.1.2

### New Features

- Add `__dir__` to OpGroup and OpenAPIClient to control attribute discovery ([#17](https://github.com/AnswerDotAI/fastspec/issues/17))


## 0.1.1

### Bugs Squashed

- fix: walk anyOf/oneOf in `_schema_props_required` ([#14](https://github.com/AnswerDotAI/fastspec/pull/14)), thanks to [@jackhogan](https://github.com/jackhogan)


## 0.1.0

### New Features

- Add sync client support (SyncTransport/SyncOpFunc) ([#15](https://github.com/AnswerDotAI/fastspec/issues/15))
- Add `__allow__` protocol to OpGroup and OpenAPIClient for simpler `allow()` usage ([#16](https://github.com/AnswerDotAI/fastspec/issues/16))

### Bugs Squashed

- fix: walk anyOf/oneOf in `_schema_props_required` ([#14](https://github.com/AnswerDotAI/fastspec/pull/14)), thanks to [@jackhogan](https://github.com/jackhogan)


## 0.0.11

### Bugs Squashed

- Adding suffixes to duplicated sanitized param names ([#7](https://github.com/AnswerDotAI/fastspec/pull/7)), thanks to [@kafkasl](https://github.com/kafkasl)


## 0.0.9


### Bugs Squashed

- guard against empty response body in _decode ([#6](https://github.com/AnswerDotAI/fastspec/pull/6)), thanks to [@ncoop57](https://github.com/ncoop57)

## 0.0.8

### New Features

- Return request response and stream events as `AttrDict` ([#5](https://github.com/AnswerDotAI/fastspec/pull/5)), thanks to [@KeremTurgutlu](https://github.com/KeremTurgutlu)


## 0.0.7

- revert dict2obj resp which was causing issues in fastllm


## 0.0.6

### New Features

- op/path tags in `group_func`, dedupe route/body/query params ([#4](https://github.com/AnswerDotAI/fastspec/issues/4))
- Handle httpx.RequestError as retryable APIError ([#3](https://github.com/AnswerDotAI/fastspec/pull/3)), thanks to [@ncoop57](https://github.com/ncoop57)

## 0.0.5

### New Features

- User defined group name parsing ([#2](https://github.com/AnswerDotAI/fastspec/issues/2))


## 0.0.4

### New Features

- Preserve OpenAPI request content type and encode bodies accordingly ([#1](https://github.com/AnswerDotAI/fastspec/issues/1))
- `metadata={"kind": "subscription"}` -> `metadata[kind]=subscription`
- `items=[{"price": "price_..."}]` -> `items[0][price]=price_...`
