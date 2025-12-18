> [!IMPORTANT]  
> (For **NYSDS developers** ONLY) 🛠️

> [!Tip]
> If you're actively developing the NYSDS Web Components and want to test local changes before publishing, you can use `npm link` to work with your local build inside this React demo project. \
> You’ll **need two terminal or command prompt windows (or tabs) open** - one for the NYSDS components repo and one for the React demo project.


1. Link your local NYSDS repo \
First, navigate to the terminal/cmd prompt tab that has your local NYSDS Web Components repo:
```
npm link
```
This creates a global symlink for the NYSDS package.

2. Link it to this React project \
Next, go to the terminal/cmd prompt tab that has your React demo project and run:
```
npm link @nysds/components
```

3. Restart the development server \
After linking, restart the Next.js development server:
```
npm run dev
```

**Now, any changes to NYSDS Web Components will be immediately reflected in this React app.**
