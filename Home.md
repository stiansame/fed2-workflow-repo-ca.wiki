**1. First Thing**

- [ ] Fork the Project Repository: The repo is [here](https://github.com/NoroffFEU/workflow-repo-ca). Start by creating a fork of the repo in your GitHub account.
- [ ] Create a New Branch: Name this branch workflow.

Make sure to keep all changes in the workflow branch as this will be needed for the PR. So if you do use sub-branches, make sure they are merged into the workflow branch. Don’t merge into the main branch.

**2. Set Up Development Tools:**

- [ ] Install and configure ESLint and Prettier
- [ ] ESLint must be configured to handle the globals used in the test files
- [ ] Set up commit hooks to ensure staged code is checked before being committed. Format HTML files and format and lint JavaScript files.

**3. Set Up Testing Tools:**
3.1 Install and configure Vitest for unit testing and test these cases:
3.1.1 isActivePath function:

- [ ] Returns true when current path matches href exactly
- [ ] Returns true for root path (“/”) when path is “/” or “/index.html”
- [ ] Returns true when current path includes the href
- [ ] Returns false when paths don’t match

3.1.2 getUserName function:

- [ ] Test that it returns the name from the user object in storage (first save a user object to storage)
- [ ] Test that it returns null when no user exists in storage

3.2 Install and configure Playwright for e2e testing and test these two cases:
3.2.1 login:

- [ ] User can successfully log in with valid credentials from environment variables. (If the login details from the lesson do not work, you can create a new user by running the project and using the register form)
- [ ] User sees an error message with invalid credentials
- [ ] Be sure to include .env in the gitignore and include an .env.example in the branch

3.2.2 navigation:

- Write a test that:

- [ ] Navigates to the home page
- [ ] Waits for the venue list to load
- [ ] Clicks the first venue
- [ ] Verifies that when the venue details page loads there are the words “Venue details” in the heading

**4. Update the README.** 
The README in the repo is almost empty. Update it to include the instructions for the repo, for example, npm install, npm run test, and any other scripts you add to the project. It should also include the names of the required environment variables (though not the actual values).

**5. Submit Your Work:**

- [ ] Open a Pull Request (PR) from your workflow branch into your own repo’s main branch.
- [ ] Do not merge the PR.
- [ ] Request a review from peers, incorporate feedback, and make any necessary changes. This is optional and not required to pass the CA.
- [ ] Submit your PR link on Moodle
- [ ] You must deliver an open Pull Request (PR) link from the workflow branch into your fork’s main branch.
- [ ] There is no requirement to host the forked project.

Resources
The repo: https://github.com/NoroffFEU/workflow-repo-ca

**Checklist**

- [ ] Eslint is installed and configured to handle test globals
- [ ] Prettier is installed and configured
- [ ] Pre-commit hooks have been set up to handle linting and formatting
- [ ] Vitest has been installed and configured
- [ ] The relevant unit tests have been written and pass
- [ ] Playwright has been installed and configured
- [ ] The relevant e2e tests have been written and pass
- [ ] The README has been updated with the relevant scripts and environment variable examples
- [ ] .env is in .gitignore
- [ ] There is a .env.example file in the branch
***
