# Welcome to the M365 Service Health App

The **M365 Service Health App** lets everyone in the organization see the current health of **Microsoft 365 Services**, without needing administrator access.

Service Health information normally appears only in the Microsoft 365 admin center. This app makes that information available to all users through a simple, easy-to-use interface.

## How It Works

1. **Data collection:** A Power Automate flow gets current service health data from Microsoft Graph.
2. **Data storage:** The flow saves the data to a SharePoint list that all users can read.
3. **Data presentation:** The app reads from that list and shows service status, incidents and advisories in a clear, user-friendly format.

## Who It's For

The app is for anyone who wants to check whether a Microsoft 365 service issue is affecting them before contacting the help desk.