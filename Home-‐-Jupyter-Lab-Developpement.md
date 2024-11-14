
FROM [Development Workflow for Applications](https://jupyterlab.readthedocs.io/en/latest/extension/extension_dev.html#dev-trove-classifiers)
```
jlpm install   # install npm package dependencies
jlpm run build  # optional build step if using TypeScript, babel, etc.
jupyter labextension install  # install the current directory as an extension
```