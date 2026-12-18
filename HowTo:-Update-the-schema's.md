Home Assistant's own schemas are written in Python, so they can't be used directly. Instead, this repository keeps a copy of the most used ones, written as TypeScript types. Every time Home Assistant changes a schema, it has to be updated here as well.

## Update a schema

The types are in the [src/language-service/src/schemas/](https://github.com/blowndotnet/vscode-ha-config/tree/dev/src/language-service/src/schemas) folder, grouped by domain: integrations in `integrations/`, dashboards in `lovelace/`. Add or change the types and properties in the right file. Comments on a property become its documentation in the editor, and `@TJS-…` tags add JSON schema details such as a `@TJS-pattern`.

`src/language-service/src/schemas/mappings.json` says which type is used for which file or integration. Each mapped type must be declared in exactly one file: when another file declares a type with the same name, the generator stops with an error, because otherwise it could pick the wrong one.

## Generate the JSON schemas

The TypeScript types are turned into JSON schemas in `src/language-service/src/schemas/json/`. That folder isn't in the repository, so the schemas are generated locally:

- `npm run compile` (and `npm run bundle`) generate them only when a schema file is newer than the generated ones.
- `npm run schema` always generates all of them.

## Test

Add a test in `src/test/suite/` that checks a valid example passes and an invalid one fails, and run `npm test`. See [Local development of this extension](Local-development-of-this-Extension).
