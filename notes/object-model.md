# Sui object model

- owned vs shared vs immutable: shared objects are where the fun is
- any public entry taking &mut shared state is an attack surface
- dynamic fields: off-the-books storage, easy to miss in review
- object deletion releases storage rebate, watch destroy patterns
