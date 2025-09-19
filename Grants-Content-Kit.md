## Summary

Community-based organizations are often small and scrappy with limited time and resources. Funding is critical for them to continue serving their communities, and oftentimes funding is secured through grants. Grant writing is a long and tedious process that is often not a fully-staffed position. Considerable turnover at smaller organizations means institutional knowledge often leaves with that turnover. This ultimately impacts how an organization tells their story, writes winning grants, and secures funding. The Grants Content Kit stores and organizes proposal content in Salesforce, allowing grant writers to streamline applications starting with their best content.


## Origin Story

[Global philanthropic funding](https://www.salesforce.com/news/stories/salesforce-gives-11m-to-restore-ecosystems-and-advance-climate-justice/) related to climate change is minimal compared with the scale of the challenge and securing that funding is competitive. The Grants Content Kit was co-designed and developed by our Community of volunteers who participated in the [Climate Justice Impact Lab](https://www.salesforce.com/blog/impact-labs-grant-content-kit) for community-based organizations focused on climate justice who struggle to tell their stories and write winning grant applications. 

## Use Cases

As a Director, I want to track the progress of all grant applications, both in progress and past, so that I can:

* Maintain oversight and accountability: Easily see the current status of each application, including submission date, review stages, decision notifications, and awarded/denied outcomes.
* Demonstrate organizational ownership: Track assigned team members and their roles within each application, ensuring clear responsibility and collaboration.
* Support grant reporting and analysis: Generate reports on application timelines, funding success rates, and key performance indicators for informed decision-making and resource allocation.

As a Grant Manager, I want to be a powerhouse in managing grant opportunities and writers so that I can:

* Own all content and streamline workflow: Securely store and manage all grant-related documents, from proposals to budgets and reports, in a central location accessible only to authorized users.
* Track grant writer progress: Gain real-time visibility into each writer's workload, deadlines, and progress on assigned proposals, enabling timely intervention and support.
* Collaborate seamlessly with writers and stakeholders: Facilitate efficient communication through built-in messaging tools, shared calendars, and version control for proposal drafts.
* Simplify grant submission and compliance: Automate repetitive tasks and formatting, ensuring accurate and compliant submissions.
* Generate insightful reports and dashboards: Analyze data on grant performance and writer productivity to generate grant success.

As a Grant Writer, I want to be a data-driven hero in creating compelling proposals that leverage our organization's rich data, so that I can:

* Craft persuasive and impactful applications: Tailor proposals to individual grant opportunities by seamlessly integrating relevant organizational data (e.g., program outcomes, beneficiary demographics, financial reports) into narratives and budget justifications.
* Collaborate efficiently with data analysts and stakeholders: Access and analyze data directly within the grant writing platform, enabling seamless collaboration and data-driven decision-making throughout the proposal development process.
* Simplify data integration and compliance: Minimize manual data entry and ensure accurate and compliant submissions through built-in data connectors and automated reporting tools.
* Focus on storytelling and narrative building: Free myself from tedious data management to focus. 


## Data Model

![Grants app Data Model](https://github.com/Salesforce-org-Impact-Labs/GrantGuides/blob/main/images/Grants_App_Data_Model_update.png?raw=true)

## Workflow

![GrantGuides Storyboard UX](https://github.com/Salesforce-org-Impact-Labs/GrantGuides/blob/main/images/GrantGuides_Storyboard_Flow.png?raw=true)

## New Custom Objects
* Grant Application - Main header object to manage and create Grant applications and related content
* Content Block - Block of content, text with attributes used in Grant application
* Section - Dynamic Sections
* Selected Item - Junction link for Grant application and content blocks
* GGW Grant State - Temporary store object keep state of user current application to share among screens.

## New Custom Reports
* Grant Key Metrics Report
* Grant Status Report
* Won Grants Over Time


# Install Grants Content Kit
1. Click on the installation link:  

[ Managed Package version](https://login.salesforce.com/packaging/installPackage.apexp?p0=04tKf0000011MD4IAM)   &nbsp;  &nbsp; 

2. Install for Admins Only (control access via permission set as noted below)

### Known Error - If Content Delivery is Disabled (It's enabled by default in most orgs)
1. Verify that the Install user has the User record option "Receive Salesforce CRM Content Email Alerts" enabled ☑️ 
![alt](https://salesforce.enterprise.slack.com/files/U03JYU54BDK/F09F1CXC0JD/screenshot_2025-09-11_at_9.54.41.png)
2. From the Waffle, navigate to "Content Deliveries and Public Links" and Enable ☑️ "Content Deliveries feature can be enabled for users"
![alt](https://salesforce.enterprise.slack.com/files/U03JYU54BDK/F09EN1JJULA/screenshot_2025-09-11_at_9.57.36.png)

# Post-Installation Steps

## Assign User Permissions
1. Navigate to **Setup**, go to **Users**, and select **Permission Sets**.
2. Select **GGW User Permissions**.
3. Click **Manage Assignments**, then assign users to this permission set.
4. **Save** your changes to confirm the correct permissions are assigned.

## Enable Topics for the Content Block Object
1. In **Setup**, search for 'Topics for Objects' using the Quick Find box, and click Topics for Objects.
**Enable Topics**
2. Scroll to find the Content Block object and click **Edit**.
3. Check the option to **Enable Topics** for the Content Block object.
4. **Save** to apply your changes.
5. On a Content Block record page, edit the layout by adding the **Topics** component to facilitate tagging and categorization.
6. **Save** your layout adjustments.

## Enable Collaboration with Chatter
1. In **Setup**, enter `Chatter Settings` in the Quick Find box, and select **Chatter Settings**.
2. Verify Chatter is enabled. If not, activate it for your organization.
3. Ensure **Feed Tracking** is enabled for the Grant Application object to allow updates and collaboration.
   - Use Quick Find to locate **Feed Tracking**, navigate to the Grant Application object, and enable feed tracking. Click **Save**.
4. From a Grant Application record page, click the gear icon and select 'Edit Page'.
   - The topics component is already on the grant application record page.  So you need to enable topics on the object before editing the page  Go to setup - topics for objects - grant applications - enable topics.  
5. Update the Record Page Layout by incorporating the **Chatter** component.
6. **Save** your layout adjustments. NOTE - When you save the page, you need to activate it and assign as org default AND as APP DEFAULT (else the managed page will still override the org default in the GCK App)


## Add Path for Status to Visualize Grant Application Progress
1. From **Setup**, use the Quick Find box to search for **Path Settings** and enable it.
2. On a Grant Application record page, click the gear icon and select 'Edit Page'.
3. **Save** your layout adjustments.

## Finalize Configuration
With Chatter and a Path set up, alongside Topics enabled for the Content Block object, your Salesforce environment is primed for effective grant management. These features enhance team collaboration, provide clear tracking of grant application progress, and streamline content organization, setting the stage for successful grant acquisition efforts.

# Customizing the Grants Content Kit

Enhance your Grants Application process by integrating key data directly into your grant management workflow. Follow these steps to add an Opportunity lookup field and create cross-object formula fields to your Grant Application records in Salesforce. This allows for more streamlined tracking of funding opportunities and better visibility into related financial details.

## Adding an Opportunity Lookup Field to Grant Applications

1. **Navigate to the Object Manager:** In Salesforce, access Setup and select Object Manager.
2. **Find and Select the Grant Application Object:** Search for and click on the Grant Application object in the list.
3. **Create New Field:** Go to the Fields & Relationships section and click on "New".
4. **Select Field Type:** Opt for "Lookup Relationship" and click "Next".
5. **Field Details:**
   - **Field Label:** Enter "Opportunity".
   - **Description and Help Text:** Provide concise guidance for future users.
6. **Configure Field:** Choose "Opportunity" as the related object to link each Grant Application to a specific funding opportunity.
7. **Set Field Details:** Adjust visibility and page layout settings based on your organizational requirements.
8. **Save the Field:** Complete the setup to add the new Opportunity lookup field to your Grant Application page layouts.
9. Add FLS to the permission set


## Creating Cross-Object Formula Fields
**UPDATE** - The recommendation is to use dynamic forms, instead of adding cross object formula fields. Make entire page layout with dynamic forms, and add whatever fields you need from there.


### Account Name

1. **Create New Formula Field:** Within Fields & Relationships for the Grant Application object, select "New" and choose "Formula" as the field type.
2. **Field Details:** Name the field "Related Account Name" and provide a description and help text.
3. **Define the Formula:** Select "Text" as the return type. Use the formula `Opportunity__r.Account.Name` to reference the Account Name from the related Opportunity. Ensure accuracy with "Check Syntax".
4. **Complete Configuration:** Adjust visibility and page layout settings as needed.

### Opportunity Amount

1. **Create New Formula Field:** Repeat the steps above, selecting "Formula" as the field type.
2. **Field Details:** Name this field "Opportunity Amount" and add a description and help text.
3. **Define the Formula:** Choose "Currency" as the return type and use `Opportunity__r.Amount` to reference the funding amount. Verify the formula with "Check Syntax".
4. **Complete Configuration:** Adjust visibility and page layout settings to suit your needs.

## Finalizing Your Configuration

- **Review and Test:** Inspect your Grant Application page layouts to ensure the new fields are correctly integrated and visible.
- **Test the Functionality:** Create or edit a Grant Application record to confirm that both the Opportunity lookup field and the formula fields for Account Name and Opportunity Amount are functioning as intended.

By meticulously following these steps, your Grants Content Kit will be enhanced with capabilities that streamline the linkage of grant applications to specific funding opportunities and automate the pulling in of relevant financial data. This improvement in your grant management process will lead to increased efficiency and effectiveness.


# Use the Grants Content Kit
## Home Tab
The Home tab shows important information about your current and past proposals. This page is customizable and can include information that's important to you and your organization. By default, this page shows lists of various proposal types and two graphs. You can also create a new grant from this page.

**1. To get started click [Initialize Sample Data]** This populates default text in the pre-defined content blocks and creates the default sections

<img width="1079" alt="Screenshot 2024-06-12 at 5 26 16 PM" src="https://github.com/SFDO-Community/GrantGuides/assets/35714113/71c394c9-72c5-4b92-935a-1f69a4a3e590">

### Edit an Existing Proposal
1. Click the **Application Name** of an existing proposal to open. You can also edit the Description and Status fields by hovering over the field and clicking the pencil icon. 
2. Once the editor opens, make changes to the proposal.
3. Save your changes. 
4. To see the updated Status of the application, refresh your page, if you don't see the update instantly. 

### Create a New Proposal
1. Click **Start New Grant Application**.
2. Add details about your proposal. 
  * Grant Name: Enter a unique name.
  * Suggested sections to include: Select the sections you want to include.
  * Search for sections: If you don't find a section in the Suggested Section list, search for a specific section. If you can't find a section in the suggested section or by searching, create a new section.
  * Create new section: Type the name of the new section and click **New Section**. The new section will appear under Suggested sections to include. Note: The new section will exist for this and all future grant proposals.
3. Save your changes.
4. To edit an existing proposal: a. Click the + icon to select a saved content block 
b. Click ‘select’ to add the text to the application
c. Click ‘save’ to close the modal


## Grant Editor Tab
The Grant Editor Tab is where you’ll create and edit grant proposals. If a grant hasn’t been created or selected, this tab will appear blank. Otherwise, this tab will populate with the proposal that was last being edited.

### Create or Edit Content Blocks in Grant Editor Page
The Grant Editor Page is intended to allow grant writers a way to quickly build a grant proposal leveraging saved content and creating new content.

Each proposal section has a menu to complete specific actions to that particular content section.
1. Add Block - Add saved content from your Content Block library. **Only content blocks associated with that section can be added.
1. Edit Block - Opens the rich text editor to allow for editing of the content block.
1. Save - Saves edits made to that content block for that particular section. Changes to a content section are not saved until this is selected. Users will know that they have saved because the rich text editor will close.
1. Refresh to see your changes.
1. Add to library - Allows users to save a content block to the library.
1. Delete - Delete the section from the Grant Editor

### Additional Actions on the Grant Editor Page
1. Manage Sections - update order of the sections that appear. Use this feature to add a new section that isn’t currently in the Grant Editor.
1. Use the refresh button if you make a change that you aren’t seeing appear in the Grant Editor page.
1. Export - Export your Grant Application to a pdf or word doc.

## Grant Applications
Use this tab to edit any grant proposal in your system or create a new grant proposal record (note, we recommend you create all new grant proposals from the Start New Grant Application button on the Home tab so you can configure the desired sections at the same time). To see all Grant Applications, select the down arrow under Grant Applications and select the ‘All’ view. Leverage the ‘pin’ icon to default to All going forward.

### Edit a Grant Application
Select a Grant Application by clicking on the name of the grant in the Grant Application Name. This will navigate you to the Grant Application Record. From here you can see important information about the grant and take actions on the selected Grant Application.

1. Edit Application: Edit the content blocks and sections associated with that particular Grant Application. This is another way to edit the Grant Application, similar to the Grant Editor tab.
1. Edit: Edit the Edit the Grant Application Record. From here you can edit the Grant Application Name, Status, etc.
1. Preview: Preview the completed grant proposal in PDF form to download.

## Sections
These are the various types of sections seen on grant proposals. Each section will store content either from an existing or new Content Block in the Grant Editor. Organizations can create sections and adjust the behavior of those sections to be recommended or suggested for all new Grant Applications.

On the Sections tab, select the dropdown arrow below ‘Sections’ and select ‘All’. Once loaded, select the pin icon next to ‘All’ to pin the list to always show all of the existing sections. If no sections appear, that means that no sections exist in your instance. We recommend you create the following sections to begin with but also recognize that each organization is different and may have their own unique needs or naming conventions. Feel free to customize these as you like.

* Goals and objectives
* Program narrative
* Executive summary
* Statement of need
* Project objectives
* Plan of action
* Budget narrative
* Contact information
* Measurable Outcomes
* Impact Narrative



### Sections Details

1. Section Name: Name used to identify the section
1. Recommended: This section will appear checked in the New Grant Application flow initiated from the Start New Grant Application button on the Home tab.
1. Suggested: This section will appear as a ‘Suggested section to include’ in the New Grant Application flow initiated from the Start New Grant Application button on the Home tab.
1. Identifies the order that this Section will appear in the ‘Suggested sections to include’ in the New Grant Application flow initiated from the Start New Grant Application button on the Home tab.
1. Section Details: Include unique details about the section so other users at your organization can quickly identify when to use a section.

## Content Blocks

Content blocks contain saved content that correspond to a Section. Content blocks can be edited or added from the Content Block tab. When first clicking on the Content Block tab, select the drop down under ‘Content Blocks’ and select the All view. Select the pin to default to this view every time you return to the content tab.

### Create a new content block

To create a new content block section, select ‘New’ on the Content Block tab.

1. Content Block Name: Name used to identify the Content Block
1. Description: The description section is where you will store the grant proposal content you want to save. The content saved in this field will be accessible in the Grant Editor.
1. Short Description: Store information in this field to quickly identify the content block.
1. Section: Identify the section this content block should be associated with. *If a content block is not associated with a section it will not appear when searching for saved content on the Grant Editor tab.

### Edit a Content Block

To edit a content block, select ‘Edit’ at the top of the page. Users can also click on the Content Block Name and once they are on the record page, select ‘Edit’ at the top of the page.

### Clone a Content Block

Content blocks can only be associated with a single section. In order to use a content block to be associated with multiple sections, users will have to create multiple copies of a single content block and update the Section for each to point to the desired sections.

To clone a Content Block, select the Content Block Name of the content block you want to clone. Once on the record page for that particular content block, click the down arrow at the top right corner of the page next to Edit and select Clone.

### Tagging

The Grant Content Kit leverages Salesforce Topics to allow organizations to add tags to content blocks. This tagging can be used to quickly identify a winning content section or to categorize like content pieces with specific types of grant proposals.

To use topics, you have to [enable](https://help.salesforce.com/s/articleView?id=experience.collab_admin_topics.htm&type=5) them on the Content Block object.

# Known Issues
#### Generate Grant Previews is limited 

To pass record context and parameters from Lightning to Visual Force requires keeping a state of current Grant record.
Lightning for security reasons (CROSS-SITE scripting attacks) do not allow any parameter passed to Visual Force because VFP is on different domain from LEX.

This reason launching preview tab with PDF view require a workaround - a state record/object.
We create a single grant state record per user-grant keeping current Grant to initialize preview page when navigating from Grant editor LWC->Preview VisualForce crossing site boundary.
As user changes to work on any new grant state record is updated with new Grant app ID.

This solution leads to limit of user can export only current grant and not able to simultaneously work on many Grants on many tabs/browsers and expect preview/export to work for all.
Only the current active Grant can export.

There are no current other fixes for this limitation in Lightning Salesforce.

#### Default metadata issues deploying to Production or sandbox org

While deploy to full org current repo has these issues in metadata that needs to be removed from package

Reports and Dashboard Folders are shared to specific user ID that only for scratch but will never exists on other target org as this examples

Dashboard Folder

`[test-kdhrnflzy1zq@example.com](mailto:test-kdhrnflzy1zq@example.com)`

```
<folderShares>
    <accessLevel>Manage</accessLevel>
    <sharedTo>test-kdhrnflzy1zq@example.com</sharedTo>
    <sharedToType>User</sharedToType>
</folderShares>
```
Report or Folder

```
<folderShares>
    <accessLevel>Manage</accessLevel>
    <sharedTo>test-kdhrnflzy1zq@example.com</sharedTo>
    <sharedToType>User</sharedToType>
</folderShares>
```
Home page layout has unknown item standard-Tags need to remove that

```
  <HomePageLayout xmlns="http://soap.sforce.com/2006/04/metadata">
    <narrowComponents>standard-CreateNew</narrowComponents>
    **<narrowComponents>standard-Tags</narrowComponents>**
    <narrowComponents>standard-RecentItems</narrowComponents>
    <wideComponents>standard-Calendar</wideComponents>
    <wideComponents>standard-Tasks</wideComponents>
    <wideComponents>standard-ProcessWorkitems</wideComponents>
    <wideComponents>standard-Dashboard</wideComponents>
</HomePageLayout>
```
App Menu - need to remove from repo it not required for any org.

For deployment to regular ORG need to enable Standard Tags feature available in classic. This can be done only from Classic Salesforce admin UI. Before deployment enable Tags using this [instruction](https://help.salesforce.com/s/articleView?id=experience.collab_admin_topics.htm&type=5)



# Developer Documentation

The GrantsGuides project is a component of the Salesforce Open Commons program. There are two ways you can contribute:
* If you are a point-and-click developer, you can use your GitHub credentials to contribute via Metecho.
* Alternatively, you can clone the GrantsGuides project to your local machine and contribute using SalesforceDX and CumulusCI. 

## Salesforce Scratch Org development with SalesforceDX and CumulusCI.
Deploy as metadata using scratch or developer org.

If you are a developer and want to customize or test-drive this app in a scratch org, this repo provides a helper script that allows for Quick Start. Follow bellow commands to set up a new scratch org.
1. Setup SalesforceDX. [See Developer Resources to setup Salesforce DX](https://github.com/SFDO-Community/GrantGuides/wiki#developer-resources).
1. [Set up CumulusCI](https://cumulusci.readthedocs.io/en/latest/tutorial.html)
1. Clone the GrantsGuides project via Github using `git clone https://github.com/SFDO-Community/GrantGuides.git`
1. Go to the project `cd GrantGuides`.
1. Use the following branch naming convention `$ git checkout -b feature/<issue-number>`.
1. Run `cci flow run dev_org --org dev` to deploy this project.
1. After your done with your development, you can run `cci task run run_tests --org dev` to run all the apex tests.
1. Push your changes to Github with `git push --set-upstream origin feature/<issue-number`, this will kick off a Github Action to run a feature build.


After this script executes the new scratch org will be created from your DevHub and source code pushed to new org. At this point you are ready to test and build. Happy blazing new trails.

There are other usefull `sfdx` helper scripts can be found in `scripts/dx` directory:

* `dxtest <org alias>` - Script to run all APEX unit tests on scratch org for this project
* `dxuser <org alias>` - Create a QA/Test ser on scratch org 

Now you have new org and this app deployed, what’s next? Here are some documentation resources to get you started if you are new to SFDX.

### Post Installation requirements
Grants Content Kit app is using Topics to tag content, the target org needs to enable topics feature after installing this package. Enable topics for the org specific for object Content Block: API Name `GGW_Content_Block__c` [How To Enable Topics for objects](https://help.salesforce.com/s/articleView?id=sf.knowledge_topics.htm&type=5)

## How Do You Plan to Deploy Your Changes?

Do you want to deploy a set of changes, or create a self-contained application? Choose a [development model](https://developer.salesforce.com/tools/vscode/en/user-guide/development-models).

## Grant Preview/Export
Preview grant document is implemented using VisualForce page rendered as PDF that enables user to view and download a document.

This page `GGW_GrantPreview` implimented using standard APEX controller extension for the reason to use this page as custom action on Grant record page as well as stand alone VisualForce Tab.

The HTML/CSS styles for this page `GGW_GrantPreview` are managed as static resource. The CSS file is in a folder `resources/css/ggw_grant_preview.css`

## Developer Resources

- [Salesforce Extensions Documentation](https://developer.salesforce.com/tools/vscode/)
- [Salesforce CLI Setup Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_setup.meta/sfdx_setup/sfdx_setup_intro.htm)
- [Salesforce DX Developer Guide](https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_intro.htm)
- [Salesforce CLI Command Reference](https://developer.salesforce.com/docs/atlas.en-us.sfdx_cli_reference.meta/sfdx_cli_reference/cli_reference.htm)

