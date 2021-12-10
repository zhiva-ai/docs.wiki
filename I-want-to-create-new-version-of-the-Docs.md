### TLDR:

1. Create a copy of the existing schema (chose latest version)
```shell
cd ./openapi
cp previous-version.yaml vX.Y.Z.yaml
```

2. Edit `info.version` attribute, and set the correct version

3. Make your changes and create PR.

[OpenAPI Specification at Swagger](https://swagger.io/specification/)

### Exmplanation

You often won't rewrite the whole documentation and even if that is a case you should reuse `.yaml` file structure. You should create a copy in `./openapi` directory. There shouldn't be any other files other than main documentation files.

We're using [Semantic Versioning](https://semver.org/) for Doc versions so adjust the version correctly. The `version` number is stored in `info.version` and that value is used by the website to select correct version.