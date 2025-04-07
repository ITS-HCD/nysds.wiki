- [Project Overview](#about-the-new-york-state-design-system-nysds)
- [Setting Up Locally](#setting-up-locally)
- [Folder Structure](#folder-structure)
- [Development Workflow](#development-workflow)
- [Release Note Guidelines](#release-note-guidelines)

# About the New York State Design System (NYSDS)

**NYSDS is New York State's design system and web component library.** This is a guide for the designers and developers building NYSDS, with information about how to set up the project locally, how to get started working on components, and how our branching strategy, build processes, and deployment processes work.

Built with [Lit](https://lit.dev/) and bundled using [Vite](https://vite.dev/), this library provides reusable **custom HTML elements** for use across New York State's digital products and services.

NYSDS uses a **monorepo structure**. That means that everything — components, design tokens, utility classes, and supporting packages — is contained in this one repository, but individual components can be published separately so developers can be strategic about what they import.

Here's how to get started building NYSDS:

> [!WARNING]  
> These technical notes may be moved to a sub-page in the future.

## Setting Up Locally

To contribute to NYSDS, you'll need to set up the project on your local machine.

### Prerequisites

Before working, you'll need to have the following installed:

- Node.js (version 16.x or higher)
- npm (included with Node.js)
- nvm (to manage different Node.js versions)
- git (repo version control)

Here are some helpful links to get you started:

- [Node.js for macOS or Linux](https://www.theodinproject.com/lessons/foundations-installing-node-js)
- [Node.js for WINDOWS](https://github.com/ITS-HCD/excelsior/wiki/Installing-Node.js-for-Windows)
- [Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
- [Connecting Git to Github](https://www.theodinproject.com/lessons/foundations-setting-up-git) --> 

> Issue Tip 1: Please be aware that in Windows, you may run into an issue with "ssh not recognized." You will need to install [OpenSSH](https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse?tabs=powershell&pivots=windows-server-2022#install-openssh-for-windows-server). After installation, navigate to the ./ssh-keygen folder to complete setup from the original link starting with ".\ssh-keygen -t ed25519" (NOTE: this is done in admin PowerShell)

> Issue Tip 2: For generating the ssh key on your local compute when you use keygen, you will need to put the id_rsa and id_rsa.pub files into o:/.ssh/id_rsa (Note: the keygen process should be done in Git Bash, not PowerShell)
 

### Cloning the Repository

First, clone the repository:

```bash
git clone https://github.com/ITS-HCD/nysds.git
```

### Installing Dependencies

Then, install all dependencies:

```bash
cd nysds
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
> We're using npm workspaces in conjunction with Vite to manage dependencies and builds across multiple packages.