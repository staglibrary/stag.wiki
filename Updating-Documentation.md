The [library documentation](https://staglibrary.io/docs/cpp/index.html) is automatically generated from the source code using the [doxygen](https://www.doxygen.nl/) tool.

## Installing doxygen

In order to build the documentation, you will need to install doxygen from [here](https://www.doxygen.nl/download.html).
The documentation is tested with doxygen 1.9.6, and it is known that it does not work with version 1.8.

You will also need [cmake](https://cmake.org/install/) to build the documentation.

## Building the documentation locally

To build and view the documentation locally, in the root directory of the stag repository, run

```
cmake --build cmake-build-release --target Documentation
```

The library documentation will then be available in the directory `cmake-build-release/docs/docs/doxygen/html/` and opening the `index.html` file in a
web browser will allow you to browse the documentation.

## Updating the documentation

The automatically generated documentation comes from a variety of sources:

- markdown files in the `docs` directory (e.g. `getting-started.md`)
- documentation comments in source code header files (e.g. `graph.h`)
- doxygen configuration files including `Doxyfile.in` and `DoxygenLayout.xml`
- static files configured in `Doxyfile.in` (e.g. the CSS files in `docss/doxygen-awesome-css`)

After making a change to the source, you can rebuild the documentation locally to see the effect it has on the generated documentation.

## Publishing the documentation

When we publish a new STAG release, we create a docs-X.Y.Z branch on the STAG github project where X.Y.Z is the release version. The documentation on the STAG website is automatically published from this branch.

To publish updated documentation, push to the latest `docs-X.Y.Z` branch, and Github Actions will automatically deploy the docs to the website.

Make sure to merge the docs branch into `main` in order to update future releases with the docs changes.