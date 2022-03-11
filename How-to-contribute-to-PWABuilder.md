# Welcome
Welcome to the PWABuilder Contribution Guide. These pages are primarily intended for those who wish to contribute to the project by submitting bug reports, suggesting new features, commenting on new ideas, or even by submitting pull requests.

Please refer to the sidebar (on the right) for details on Contributing.



## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](opencode@microsoft.com) with any additional questions or comments.

## Contributing to PWABuilder

If you are not sure how you can contribute to the site, start with our issues. Issues labeled [help wanted](https://github.com/pwa-builder/PWABuilder/labels/help%20wanted%20%3Araising_hand%3A) are good issues to submit a PR for. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.


Once you are ready to do your first contribution, follow these steps to get setup for contributing code to the PWABuilder!

* [Setup the development environment](#Setup-the-development-environment)
* [Clone and build the project](#Clone-and-build-the-project)
* [Develop](#Developing)
* [Git workflow](#Git-workflow)
* [Submitting a pull request and participating in code review](#Submitting-a-pull-request-and-participating-in-code-review)
* [Quality assurance for new features](#Quality-assurance-for-new-features)

For more advanced topic, see the nav bar on the right.

## Setup the development environment

Before cloning the repository, make sure you've installed the following prerequisites

### Required (in this order)
[Git (latest version)](https://git-scm.com/)

[Node.JS](https://nodejs.org/)
nodejs v12 or nodejs v14 is supported.

[Yarn](https://yarnpkg.com/)

in your favorite shell, run npm install -g yarn

### Recommended
* [VS Code](https://code.visualstudio.com/) (or your favorite code editor)

    We also recommend to install the [workplace recommended extensions](https://github.com/microsoftgraph/microsoft-graph-toolkit/blob/main/.vscode/extensions.json) once you've opened the cloned project in vscode.


## Clone and build the project

1. Clone the repository and navigate to the project root.

    ```bash
    > git clone https://github.com/microsoftgraph/microsoft-graph-toolkit

    > cd microsoft-graph-toolkit
    ```

1. Install all dependencies

    ```bash
    > yarn
    ```

1. Build the project

    ```bash
    > yarn build
    ```

> **NOTE** it will take few minutes to install all dependencies and build the project
# Developing
There are several ways to "run" the project and test your changes. All have pros and cons and you might find using a combination of these as you are developing and testing changes.
### 1. `yarn start`

```bash
> yarn start
``` 

The main start script will spin up a basic web server and open the browser pointing to the *index.html* in the root of the repo. This script will also start up the typescript compiler in watch mode which will reload the page as you are changing the code.

You can use *index.html* while developing and this is, for most scenarios, the fastest way to see your changes. However, please **DO NOT** commit any changes to this file unless you've already discussed this with the maintainers. We'd like to keep the *index.html* file simple and clean which makes it easier to use for debugging.

### 2. `yarn start:storybook`

```bash
> yarn start:storybook
```

This script will launch storybook, the local version of mgt.dev. It will also watch for any changes to the source files and reload the story as you are working. See [Storybook](./Storybook) for how to use storybook for development.

### 3. Running samples

The repository also contains several samples in the samples folder that make it easier to developer and test specific features. For example, the *react-app* sample is useful when working on the `@microsoft/mgt-react` package.

Each samples contains a readme with instructions on how to run it. In most cases, you will be able to navigate to the folder and run `start`. For example:

```bash
> cd ./samples/react-app

> yarn start
```
## Git workflow

The PWABuilder team uses the [GitHub flow](https://guides.github.com/introduction/flow/) where most development happens directly on the `main` branch. The `main` branch should always be in a healthy state which is ready for release. In general, you will use the `main` branch as the base for your Pull Requests unless a maintainer has specified a different branch. 

If your change is complex, please clean up the branch history before submitting a pull request.
You can use [git rebase](https://docs.microsoft.com/en-us/azure/devops/repos/git/rebase#squash-local-commits) to group your changes into a small number of commits which we can review one at a time.

When completing a pull request, we will generally squash your changes into a single commit. Please let us know if your pull request needs to be merged as separate commits.

## Submitting a pull request and participating in code review

Writing a good description for your pull request is crucial to help reviewers and future maintainers understand your change. Make sure to complete the pull request template to avoid delays. More detail is better.

- [Link the issue you're addressing in the pull request](https://github.com/blog/957-introducing-issue-mentions). Each pull request must be linked to an issue.
- Describe _why_ the change is being made and _why_ you've chosen a particular solution.
- Describe any manual testing you performed to validate your change.
- Ensure the appropriate [documentation](./Documentation) has been added and linked to the Pull Request

Please submit one pull request per issue. Large pull requests which have unrelated changes can be difficult to review.

After submitting a pull request, core members of the project will review your code.

Often, multiple iterations will be needed to responding to feedback from reviewers.


## Quality assurance for new features

When submitting a new Pull Request, we will be looking for the following items and may ask you to complete them before we can do a full review:

1. Run `yarn build` locally to make sure the build will not fail and any autogenerated code has been committed
1. Test your feature in at least two browsers (Edge + 1 non-Chromium based browser)
1. Ensure the code is properly documented following the [jsdoc](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html) syntax. We expect all public APIs to be fully documented
1. Update the [documentation](./Documentation) when necessary and link a documentation PR
1. Follow the [accessibility guidance](https://developer.mozilla.org/en-US/docs/Web/Accessibility) for web development
1. If introducing breaking changes, make sure to document those and describe why they are necessary. Keep in mind, any breaking changes will delay your feature until the next major release.