# Publishing VSCode Theme

## Prerequisites

You'll need a few things to get started.

- Node.js
- NPM (if you have node installed, you probably have this)
- A browser
- A Microsoft account
- An Azure DevOps account (I'll walk you through how to set this up below)

## Install the Needed Software

```bash
npm install -g yo generator-code vsce
```

### Accounts

We'll need to set up a couple accounts to prep for publishing your theme.

### Azure DevOps

1. Go to [dev.azure.com](https://dev.azure.com/)
2. Click "Start free" and login with your microsoft account.
3. Name your DevOps organization
4. Click on the user settings icon in the top right, and choose "Personal access tokens" from the dropdown.
5. Create a new access token

- Name - Name the token whatever you want
- Organization - Choose "All accessible organizations" from the dropdown
- Expiration - Choose "Custom defined" and choose a date, I chose a date as far in the future as I could (a year).
- At the bottom of the popup click "Show all scopes" and check the "Manage" box in the "Marketplace" section
- Create the access token
- Copy the token and save it somewhere safe
- Note: You may not see the token listed after you create it. This is because the filter at the top is likely set to your - organization. Click the access scope dropdown and choose "All accessible organizations" and your token should show up.

### Visual Studio Marketplace

1. Go to [marketplace.visualstudio.com/manage](https://marketplace.visualstudio.com/manage)
2. Create a publisher

- Fill out the name field (id should automatically be generated based on the name)
- Name and id are the only required fields, but fill out the others as desired.
- Hit "Create" and prove you aren't a robot with the popup image challenge.

### Final Prep

We're almost there, we just need to tweak a few things in the project to match the accounts you created above.

Open `package.json` in your theme project and add the following

```json
"package": "YourVSMarketplaceID",
"keywords": [
  "some",
  "descriptive",
  "keywords",
],
```

## Publishing

At this point all the hard stuff is done. You can now publish you theme. First login to vsce with the publisher id from Visual Studio Marketplace, and the personal access token from Azure DevOps. Then you can package and publish your extension!

```bash
vsce login your_publisher_id
vsce package
vsce publish
```
