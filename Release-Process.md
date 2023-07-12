To release a new version of the STAG library, use the following process.

* Checkout a new release branch locally: `git checkout -b release-X.Y.Z
* Update the `stag_lib/stag.h` file with the new release version
* Update `test/stag_test.cpp` with the new release version
* Update the PROJECT_NUMBER option in the 'docs/Doxyfile.in' file with the new release version
* Update the CHANGELOG, replacing the 'unreleased' section with the release version and date
* Update the `getting-started.md` document to use the latest release number in the installation instructions
* Build and test the code, and ensure all tests pass
* Commit the changes
* Push the release branch to GitHub: `git push --set-upstream origin release-X.Y.Z`

Then, on GitHub:

* Create and merge a pull request for the release branch into the main branch, ensuring that the automated tests are passing
* From the main page of the `stag` project, click `Create new release`
* Fill in the release details
  * create a new tag named `vX.Y.Z` where X.Y.Z is the new release version
  * Release title is `Version X.Y.Z`
  * In the description, copy the section of the CHANGELOG corresponding to this release.
  * Add a table with a link to the documentation page and source code downloads - check a previous release for examples of the table format.
* Click 'Publish Release'.
* Create a new branch from `main` called `docs-X.Y.Z`. This will automatically update the documentation on the website.
* Once the new documentation is pushed to the staglibrary website, update the `index.html` file in the `docs/cpp` directory of the staglibrary git repository to redirect to the new docs version.
* Update the `docs/cpp/version.txt` file on the staglibrary website git repository to use the latest version string.

If there is a milestone corresponding to this release, go to [https://github.com/stagorg/stag/milestones](https://github.com/stagorg/stag/milestones) and close the milestone.

Take a break to reward yourself :)
