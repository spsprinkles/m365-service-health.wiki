## Overview

The M365 Service Health App is a SharePoint Framework (SPFx) web part. It reads service health data from a SharePoint list and shows it to users in a clear, easy-to-use interface. To install it, you deploy the SPFx package to an app catalog, add the web part to a page and let the app create its SharePoint list.

### Download the Package

Download the `m365-service-health.sppkg` file from the [M365 Service Health releases](https://github.com/spsprinkles/m365-service-health/releases) page.

### Prerequisites

Before you begin, make sure that:

- You have the `m365-service-health.sppkg` file.
- You are a **SharePoint Administrator** (for the tenant app catalog) or a **Site Collection Administrator** (for a site collection app catalog).
- You have **Owner** permissions on the site that will host the app.

---

## Step 1: Deploy to the App Catalog

You can deploy the SPFx package to either the **tenant app catalog** or a **site collection app catalog**.

| App Catalog | Scope |
|-------------|-------|
| **Tenant** | Makes the app available to sites across the tenant. |
| **Site collection** | Makes the app available only to that site collection. |

### To deploy the package

1. Go to the app catalog you want to use.
2. Open the **Apps for SharePoint** library.
3. Select **Upload** and choose `m365-service-health.sppkg`.
4. When the deployment dialog appears, select **Make this app available to all sites** (or the equivalent option).
5. Select **Deploy** (or **Enable app**).

> [!NOTE]
> If you don't make the app available to all sites, you must add it to each site manually from **Site contents** > **New** > **App**. For details, see Microsoft's [Tenant-scoped solution deployment for SharePoint Framework solutions](https://learn.microsoft.com/en-us/sharepoint/dev/spfx/tenant-scoped-deployment).

---

## Step 2: Create or Choose a Page

Go to the SharePoint site where the M365 Service Health data will be stored and shown.

### Option A: Create a New Page

1. Select **New** > **Page**.
2. Choose a page template and enter a page title.
3. Hover over a section and select the **+** (Add a new web part) icon.
4. Under **Advanced**, select **M365 Service Health**.

### Option B: Use an Existing Page

1. Go to the page and select **Edit** in the upper-right corner.
2. Hover over the section where you want the app and select the **+** (Add a new web part) icon.
3. Under **Advanced**, select **M365 Service Health**.

> **Tip:** If you can't find the web part under **Advanced**, type **M365 Service Health** in the web part search box.

---

## Step 3: Install the List

The first time the web part loads, it shows an **installation dialog**. The app needs this list to store the M365 Service Health data it shows.

1. Select **Install**.
2. Wait for the confirmation that the list was created.

> [!IMPORTANT]
> Write down this list's **List ID**. You need it to configure the Power Automate flow, especially in higher impact level environments. See [Higher Impact Levels](https://github.com/spsprinkles/m365-service-health/wiki/Installation#higher-impact-levels).

---

## Step 4: Configure Security

After the list is installed, the **security dialog** appears. The app uses the site's default SharePoint groups to control access:

| Group | Access |
|-------|--------|
| **Owners** | Full control of the app and its list. |
| **Members** | Contribute access to the list. |
| **Visitors** | Read-only access to view service health information. |

By default, the list **inherits** permissions from the site.

1. Select **Configure**. This breaks permission inheritance on the list and applies the default Owners, Members and Visitors groups.
2. Select **Refresh** to reload the page.

> [!NOTE]
> Every user who needs to see service health information must belong to at least the site's **Visitors** group, or have equivalent read access.

---

## Step 5: Publish the Page

1. Select the web part and open its **properties pane** (the pencil icon).
2. Review the configuration options and update them as needed.
3. Select **Republish** (or **Publish** for a new page) to make the page available to users.

---

## Next Steps

After the SPFx solution is deployed, set up the Power Automate flow that fills the list with service health data. See [Power Automate Flow](https://github.com/spsprinkles/m365-service-health/wiki/Flow).