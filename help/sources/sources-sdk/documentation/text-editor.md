---
keywords: Experience Platform;home;popular topics;sources;connectors;source connectors;sources sdk;sdk;SDK
solution: Experience Platform
title: Create Sources Documentation with a Local Text Editor
description: Learn how to use your local environment to author documentation for your source and submit a pull request (PR).
exl-id: 4cc89d1d-bc42-473d-ba54-ab3d1a2cd0d6
TQID: https://experienceleague.adobe.com/2cI60PYEFSn-EAZCnKuJDC9TO7Qys6-pfCzzLHjEL2E
product_v2:
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
---
# Use a text editor in your local environment to create a sources documentation page

Use a local text editor to write documentation for your source and submit it for review through a GitHub pull request (PR).

>[!TIP]
>
>For additional help with your documentation workflow, see these resources from the Adobe Contributor Guide: <ul><li>[Install Git and Markdown Authoring tools](https://experienceleague.adobe.com/docs/contributor/contributor-guide/setup/install-tools.html)</li><li>[Set up Git repository locally for documentation](https://experienceleague.adobe.com/docs/contributor/contributor-guide/setup/local-repo.html)</li><li>[GitHub contribution workflow for major changes](https://experienceleague.adobe.com/docs/contributor/contributor-guide/setup/full-workflow.html)</li></ul>

## Prerequisites

Install [GitHub Desktop](https://desktop.github.com/) on your local machine before you begin.

## Connect to GitHub and set up your local authoring environment

Navigate to the [Adobe Experience Platform GitHub repository](https://github.com/AdobeDocs/experience-platform.en).

![Experience Platform GitHub repository with Code selected as the first tab in the repository navigation, before Issues. Repository files and folders appear below the branch selector.](../assets/platform-repo.png)

On the main page of the Experience Platform GitHub repository, select **Fork**.

![Experience Platform GitHub repository with the Fork button highlighted in the repository header, between Watch and Star buttons.](../assets/fork.png)

To clone the repository to your local machine, select **[!UICONTROL Code]**. From the dropdown menu that appears, select **[!UICONTROL HTTPS]** and then select **[!UICONTROL Open with GitHub Desktop]**.

>[!TIP]
>
>For more information, see the tutorial on [setting up Git repository locally for documentation](https://experienceleague.adobe.com/docs/contributor/contributor-guide/setup/local-repo.html#create-a-local-clone-of-the-repository).

![GitHub Code dropdown open. HTTPS is selected under Clone, and Open with GitHub Desktop is highlighted](../assets/open-git-desktop.png)

Wait for GitHub Desktop to clone the `experience-platform.en` repository.

![GitHub Desktop with Cloning experience-platform.en centered in the workspace. A progress bar appears directly below the heading, followed by the receiving objects status.](../assets/cloning.png)

Once cloning is complete, create a new branch in GitHub Desktop. Select **Main** from the top navigation and then select **New branch**.

![GitHub Desktop with Current Branch expanded beside Current Repository in the toolbar. New Branch is highlighted to the right of the Filter field, above the branch list.](../assets/new-branch.png)

In the popover panel that appears, enter a descriptive name for your branch, and then select **Create branch**.

![GitHub Desktop Create a Branch dialog with create-source-documentation entered in the Name field. Create Branch is highlighted beside Cancel, below the branch information.](../assets/create-branch-vs.png)

Next, select **Publish branch**.

![GitHub Desktop with Publish branch highlighted to the right of the explanation in the Publish your branch panel, directly above the external editor panel.](../assets/publish-branch.png)

## Author the documentation page for your source

Use your [preferred text editor](https://experienceleague.adobe.com/docs/contributor/contributor-guide/setup/install-tools.html#understand-markdown-editors) to create the documentation page for your source.

Adobe recommends [Visual Studio Code](https://code.visualstudio.com/) with the Adobe Markdown Authoring extension. To install the extension, launch Visual Studio Code, and then select the **Extensions** tab in the left navigation.

![Visual Studio Code with Extensions highlighted in the left activity bar, directly below Run and Debug. The Explorer sidebar appears immediately to its right.](../assets/extension.png)

Next, enter `Adobe Markdown Authoring` into the search bar and then select **Install** from the page that appears.

![Visual Studio Code with Adobe Markdown Authoring entered in the Extensions sidebar search field. Install is highlighted beneath the extension description, beside Auto Update and above the Details tab.](../assets/install.png)

Download the [sources documentation template](../assets/api-template.zip) and extract the file to `experience-platform.en/help/sources/tutorials/api/create/...`. Replace [`...`] with your source category. For example, use the `databases` folder for a database source.

Finally, follow the instructions in the template and edit it with the relevant information about your source.

![Sources documentation template open in the Visual Studio Code editor, between the Explorer sidebar and the document minimap. The highlighted content includes instructions, prerequisites, and API examples.](../assets/edit-template.png)

## Submit your documentation for review

To create a pull request (PR) and submit your documentation for review, save your work in [!DNL Visual Studio Code] (or your preferred text editor). In GitHub Desktop, enter a commit message and select **Commit to create-source-documentation**.

![GitHub Desktop with documentation changes in the main pane. The highlighted commit button appears below the Summary and Description fields in the Changes sidebar.](../assets/commit-vs.png)

Next, select **Push origin** to upload your work to the remote branch.

![GitHub Desktop with Push origin highlighted in the toolbar immediately to the right of Current Branch. The workspace states that one local commit is waiting to be pushed.](../assets/push-origin.png)

To create a pull request, select **Create Pull Request**.

![GitHub Desktop with Create Pull Request highlighted to the right of the current branch explanation, in the panel directly above Open the repository in your external editor.](../assets/create-pr-vs.png)

Ensure that the base and compare branches are correct. Add a note to the PR describing your update and then select **Create pull request**. This opens a PR to merge your working branch into the main branch of the Adobe repository.

>[!TIP]
>
>Leave the **Allow edits by maintainers** checkbox selected to ensure that the Adobe documentation team can make edits to the PR.

![GitHub pull request form with branch selectors above Add a title and Add a description. Create pull request is highlighted below the description field, immediately to the right of Allow edits by maintainers.](../assets/create-pr.png)

Confirm that your pull request appears on the **Pull requests** tab of the [Adobe Experience Platform GitHub repository](https://github.com/AdobeDocs/experience-platform.en).

![GitHub with Pull requests selected between Issues and Actions in the repository navigation. The newly created Documentation for UI Template pull request is highlighted as the first entry directly below the list filters.](../assets/confirm-pr.png)
