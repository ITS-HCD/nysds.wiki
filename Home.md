- [Project Overview](#about-excelsior)
- [Setting Up Locally](#setting-up-locally)
- [Folder Structure](#folder-structure)
- [Development Workflow](#development-workflow)
- [Release Note Guidelines](#release-note-guidelines)

# About Excelsior

**Excelsior is New York State's design system and web component library.** This is a guide for the design developers building Excelsior, with information about how to set up the project locally, how to get started working on components, and how our branching strategy, build processes, and deployment processes work.

 Built with [Lit](https://lit.dev/) and bundled using [Rollup](https://rollupjs.org/), this library provides reusable **custom HTML elements** for use across New York State's digital products and services.

Excelsior uses a **monorepo structure**. That means that everything — components, design tokens, utility classes, and supporting packages — is contained in this one repository, but individual components can be published separately so developers can be strategic about what they import.

Here's how to get started building Excelsior:

> [!WARNING]  
> These technical notes may be moved to a sub-page in the future.

## Setting Up Locally

To contribute to Excelsior, you'll need to set up the project on your local machine.

### Prerequisites

Before working, you'll need to have the following installed:

- Node.js (version 16.x or higher)
- npm (included with Node.js)
- nvm (to manage different Node.js versions)
- git (repo version control)

``Here are some helpful links to get you started:``
- [Node.js for macOS or Linux](https://www.theodinproject.com/lessons/foundations-installing-node-js)
- [Node.js for WINDOWS](https://github.com/ITS-HCD/excelsior/wiki/Installing-Node.js-for-Windows)
- [Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Connecting Git to Github](https://www.theodinproject.com/lessons/foundations-setting-up-git) --> 
> Issue Tip 1: Please be aware that in Windows, you may run into an issue with "ssh not recognized." You will need to install [OpenSSH](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell&pivots=windows-server-2022#install-openssh-for-windows-server). After installation, navigate to the ./ssh-keygen folder to complete setup from the original link starting with ".\ssh-keygen -t ed25519" (NOTE: this is done in admin PowerShell)
> Issue Tip 2: For generating the ssh key on your local compute when you use keygen, you will need to put the id_rsa and id_rsa.pub files into o:/.ssh/id_rsa (Note: the keygen process should be done in Git Bash, not PowerShell)
 

### Cloning the Repository

First, clone the repository:

```bash
git clone https://github.com/ITS-HCD/excelsior.git
```

### Installing Dependencies

Then, install all dependencies:

```bash
cd excelsior
npm install
```
## Folder Structure

Here's a breakdown of the component library's folder structure:

```bash
/
├── dist/                               # Compiled output for the full component library
├── package.json                        # Main package.json with npm workspaces configuration
├── tsconfig.json                       # Main TypeScript configuration
├── vite.config.js                      # Main Vite configuration for bundling
└── packages/                           # Individual components
    ├── nys-button/                     # Example component package
    │   ├── src/
    │   │   ├── index.ts                # Entry point for the NYS Button component
    │   │   ├── nys-button.mdx          # Storybook documentation
    │   │   ├── nys-button.stories.ts   # Storybook stories
    │   │   ├── nys-button.test.ts      # Web test runner tests
    │   │   └── nys-button.ts           # Source code
    │   ├── dist/                       # Compiled output for the component
    │   ├── tsconfig.json               # Component-specific TypeScript configuration
    │   ├── vite.config.js              # Component-specific Vite build configuration
    │   └── package.json                # Component-specific npm package configuration
    └── ...                             # Additional components
```

Each component under `packages/` follows this structure. When adding new components, please use this pattern.

> [!NOTE]  
> We're using npm workspaces in conjunction with RollUp to manage dependencies and builds across multiple packages.

## Development Workflow

Code cannot be pushed directly to `main` or `develop`, so you'll need to use a custom branch and pull requests (PRs). 

1. Create a branch following our [branching strategy](#branching-strategy) and switch to it;
2. Make your code changes, review, test, and commit. 
3. After completing your updates, submit a pull request (PRs) for approval. 
4. Once reviewed and approved, the PR will be merged into the respective branch.

### Branching Strategy

- **Main Branch**
  **main**: The stable, production-ready branch. All changes are merged here via pull requests from the `develop` branch once they are ready for release.
- **Develop Branch**  
    **develop**: The branch where features, bug fixes, and other changes are combined. This is the branch used for testing and quality assurance before being merged into `main`. All work is merged here first from all other branches.
- **Feature Branches**
  **feature/[short-description]**: For new components or significant feature additions,  e.g. `feature/new-button-component`
- **Bug Fix / Hotfix Branches**
  **fix/[short-description]**: For bug fixes or minor improvements, e.g. `fix/button-hover-state`
- **Chore Branches**
  **chore/[short-description]**: For maintenance tasks such as dependency updates or refactoring, e.g. `chore/update-dependencies`
- **Documentation Branches**
  **docs/[short-description]**: For documentation updates or changes to guidelines, e.g. `docs/update-button-guidelines`

### Running the Development Server

To develop or modify components, start the development server. This command bundles the components and watches for changes, rebuilding automatically when files are modified.

```bash
npm run build:watch
```

### Building the Library

To build the library for production or to verify a complete build locally, use the following commands:

Build the entire library:

```bash
npm run build
```

Build all individual packages:

```bash
npm run build:packages
```

### Linting

Before committing code, run the linter to check for any style or syntax issues that may conflict with our code standards. 

To lint the entire project:

```bash
npm run lint
```

You can attempt to fix linting issues automatically:

```bash
npm run lint:fix
```

You can also lint or lint fix only components:

```bash
npm run lint:packages
npm run lint:fix:packages
```

### Pull Requests and Code Reviews

All contributions to the `develop` and `main` branches must go through a pull request.

#### Pull Request Process

**Submit a Pull Request**: Open a pull request targeting the `develop` branch. Please include:

- A brief summary of the changes.
- Breaking changes and how to adapt.
- Links to relevant issues. If none exist, create one before submitting the PR.

#### Important Notes

- Make sure you've pulled the latest changes from `develop` before filing a PR.
- At least one approval is required before the PR can be merged.
- If you add new commits after your PR is approve, you'll need to get it approved again.
- Only authorized maintainers can push directly to `main`.

## Recommended VSCode Extensions
- lit-html: syntax highlighting for html and js in tagged template strings
- es6-string-css: syntax highlighting for css in tagged template literals

## Release Note Guidelines


### Format 1: Human-friendly
- Target: A marketing one-pager that will be distributed on shared Teams channels
- Tone: conversational, friendly, easy-to-understand
- Easy-to-understand explanation of technical concepts
- Focus on the value to real people (e.g. why this matters)
- Thank real people for their contribution (prioritize feature ownership by specific individuals)

### Format 2: Technical 
- Target: displayed in GitHub repo release and Excelsior site release page
- Tone: Somewhat formal, succinct technical explanations
- Links to relevant issues, tickets, repos, etc.
- Where relevant descripe: packages updated (if relevant), A11Y updates, Breaking changes, Markup changes, description of change
- Continue to thank people for their contributions