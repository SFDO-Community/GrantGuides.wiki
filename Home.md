# Grants Content Kit
Community-based organizations are often small and scrappy with limited time and resources. They need funding in order to continue to serve their communities and oftentimes secure that funding through grants. [Global philanthropic funding](https://www.salesforce.com/news/stories/salesforce-gives-11m-to-restore-ecosystems-and-advance-climate-justice/) related to climate change is minimal compared with the scale of the challenge and securing that funding is competitive. Grant writing is a long and tedious process that is often not a staffed position at a CBO. There is also a considerable amount of turnover at these smaller organizations which means institutional knowledge often leaves with that turnover. The staff member writing grants needs assistance crafting their message and telling their story in order to write winning grants and secure funding.


# About

The Grants Content Kit helps organizations write award-winning grants faster and more easily. Co-designed and developed by our Community of volunteers who participated in the [Climate Justice Impact Lab](https://www.salesforce.org/blog/impact-labs-three-climate-justice/?_ga=2.248248132.297731808.1659462956-2124390505.1659462956), the Grants Content Kit was developed for community-based organizations focused on climate justice who struggle to tell their story and write winning grants. The kit stores and organizes grant proposal content in Salesforce, allowing grant writers to streamline applications starting with their best content. 

## Data Model

![Grants app Data Model](https://github.com/Salesforce-org-Impact-Labs/GrantGuides/blob/main/images/Grants_App_Data_Model.png?raw=true)

## Workflow

![GrantGuides Storyboard UX](https://github.com/Salesforce-org-Impact-Labs/GrantGuides/blob/main/images/GrantGuides_Storyboard_Flow.png?raw=true)

# Get Grants Content Kit
1. Install as unlocked package: https://login.salesforce.com/packaging/installPackage.apexp?p0=04t8a000001B8vsAAC
2. Assign 'GGW User Permissions' permission set to Grants Content Kit user 
* Go to Setup -> Users -> Permission Sets
* Click on the GGW User Permissions
* Select 'Manage Assignments' and assign any Grants Content Kit user to that permission set

# Use Grants Content Kit
## Home Tab:
This page showcases important information about your current and past grant proposals. This page is customizable and can showcase information that is important to you and your organization. By default this page will show three listviews for various proposal types and two graphs. Users can also create a new grant from this page.

### Edit a Proposal from the Home Tab:
Click the Application Name of the Application you’d like to edit. Users can also make edits to the description or status by hovering over the field and selecting the pencil icon. Once editing, make the necessary changes and select Save. Text updates such as description will be reflected immediately. If the status field that will update the view a proposal will appear in is changed, leverage the refresh buttons or refresh the entire page.

### Create a new Grant Proposal:
To begin a new grant proposal, select the ‘Start New Grant Application’ button on the Home tab.
In the next screen, you have the option to name and configure the grant proposal.
1. Grant Name: Select a unique name to call your grant proposal
2. Suggested sections to include: A list of common proposal sections seen on most grants. Select the section by checking off the box.
3. Search for sections: Users can search for sections that they do not see in the suggested section list. To search for a section click in the search box and begin typing. Results will appear once you begin to type. If you are unable to find a section in the suggested section or by searching, you can create a new section.
4. Creating a new section: Users can create a new section if the specific section they need does not exist. To do so type the name of the new section in the provided box and select ‘New Section’. Once created, the new section will appear in the ‘Suggested sections to include’ column. **Newly created sections will exist for this and all future grant proposals.

## Grant Editor Tab:
The Grant Editor Tab is where you’ll create and edit grant proposals. If a grant hasn’t been created or selected, this tab will appear blank. Otherwise, this tab will populate with the proposal that was last being edited.

### Create or Edit Content Blocks in Grant Editor Page
The Grant Editor Page is intended to allow grant writers a way to quickly build a grant proposal leveraging saved content and creating new content.

Each proposal section has a menu to complete specific actions to that particular content section.
1. Add Block - Add saved content from your Content Block library. **Only content blocks associated with that section can be added.
2. Edit Block - Opens the rich text editor to allow for editing of the content block.
1. * Save - Saves edits made to that content block for that particular section. Changes to a content section are not saved until this is selected. Users will know that they have saved because the rich text editor will close.
1. * Refresh to see your changes.
1. * Add to library - Allows users to save a content block to the library.
1. * Delete - Delete the section from the Grant Editor

### Additional Actions on the Grant Editor Page
1. Reorder - update order of the sections that appear. Use this feature to add a new section that isn’t currently in the Grant Editor.
1. Use the refresh button if you make a change that you aren’t seeing appear in the Grant Editor page.
1. Export - Export your Grant Application to a pdf.



# Developer Documentation

## Create a Scratch Org

The GrantsGuides is a Salesforce DX project that can deploy to a target org in 2 methods.

Deploy as metadata using scratch or developer org.

If you are a developer and want to customize or test-drive this app in a scratch org, this repo provides a helper script that allows for Quick Start. Follow bellow comands to set up a new scratch org.

```
$ git clone https://github.com/Salesforce-org-Impact-Labs/GrantGuides.git

$ cd GrantGuides

$ scripts/dx/dxorg <org alias> <OPTIONAL: days for scratch org. Default 30>
```
After this script executes the new scratch org will be created from your DevHub and source code pushed to new org. At this point you are ready to test and build. Happy blazing new trails.

There are other usefull `sfdx` helper scripts can be found in `scripts/dx` directory:

* `dxtest <org alias>` - Script to run all APEX unit tests on scratch org for this project
* `dxuser <org alias>` - Create a QA/Test ser on scratch org 

Now you have new org and this app deployed, what’s next? Here are some documentation resources to get you started if you are new to SFDX.

### Post Installation requirements
Grants Content Kit app is using Topics to tag content, the target org needs to enable topics feature after installing this package. Enable topics for the org specific for object Content Block: API Name `GGW_Content_Block__c` [How To Enable Topics for objects](https://help.salesforce.com/s/articleView?id=sf.knowledge_topics.htm&type=5)

## How Do You Plan to Deploy Your Changes?

Do you want to deploy a set of changes, or create a self-contained application? Choose a [development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models).

## Configure Your Salesforce DX Project

The `sfdx-project.json` file contains useful configuration information for your project. See [Salesforce DX Project Configuration](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_ws_config.htm) in the _Salesforce DX Developer Guide_ for details about this file.

## Grant Preview/Export
Preview grant document is implemented using VisualForce page rendered as PDF that enables user to view and download a document.

This page `GGW_GrantPreview` implimented using standard APEX controller extension for the reason to use this page as custom action on Grant record page as well as stand alone VisualForce Tab.

The HTML/CSS styles for this page `GGW_GrantPreview` are managed as static resource. The CSS file is in a folder `resources/css/ggw_grant_preview.css`

## Developer Resources

- [Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)

