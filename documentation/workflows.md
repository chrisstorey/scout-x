# Workflows and Screens for Scout

This document describes the user workflows and the screens that make up the Scout application.

## 1. Main Workflow: Finding a Service

This workflow describes the primary user journey for finding a suitable service.

1.  **User lands on the homepage.** The user is presented with the **Search and Results Screen**.
2.  **User enters search criteria.** The user can enter keywords into the "Search" box and a location (e.g., a postcode or town) into the "Where" box.
3.  **User applies filters.** On the left-hand side, the user can apply filters to narrow down the results. These include:
    - Access needs
    - Ages
    - Days of the week
    - etc.
4.  **The results list updates automatically.** As the user types or applies filters, the list of services on the right-hand side updates in real-time.
5.  **User clicks on a service.** When the user finds a service they are interested in, they click on it in the results list.
6.  **The Service Detail screen is displayed.** A dialog box or a new view appears, showing the full details of the selected service.

## 2. Screen: Search and Results

This is the main screen of the application. It is composed of the following components:

- **Header:** Contains the logo and main navigation.
- **Search Bar:** Allows users to search by keyword and location.
- **Filters:** A panel on the left side of the screen with various filter options. This is composed of multiple `Filter` components.
- **Results List:** The main content area, which displays a list of `ServiceCard` components, one for each service in the search results.
- **Map View Toggle:** A "Show map" button that likely displays the results on a map.

![Search and Results Screen](https://github.com/wearefuturegov/scout-x/raw/develop/docs/intro-scout.png?raw=true)

## 3. Screen: Service Detail

This screen is displayed when a user selects a service from the results list. It typically appears as a dialog box (`DetailDialog`) overlaying the search and results screen. It contains:

- **Service Name:** The name of the service.
- **Service Description:** A detailed description.
- **Map:** A `Map` component showing the location of the service.
- **Contact Information:** Address, phone number, email, etc.
- **Schedule:** A table (`ScheduleTable`) showing the opening times.
- **Categories/Taxonomies:** A list of tags indicating the type of service.
- **"Add to pins" button:** Allows the user to add the service to their pinboard.

## 4. Workflow: Using the Pinboard

This workflow describes how a user can save and share services.

1.  **User adds services to the pinboard.** From the **Service Detail** screen, the user clicks the "Add to pins" button (`PinboardButton`).
2.  **User navigates to the pinboard.** The user clicks on the "Pinboard" link (`PinboardLink`), which is likely in the header.
3.  **The Pinboard screen is displayed.** The user sees a list of all the services they have pinned.
4.  **User shares the pinboard.** The user clicks a "Share" button. A dialog (`ShareDialog`) appears, asking for an email address.
5.  **User enters an email and clicks "Send".** The application triggers a serverless function (`send-email.js`) to send an email containing a link to the user's pinboard.

## 5. Screen: Pinboard

The pinboard screen (`PrintablePinboard`) displays a list of the services the user has saved. Each service is likely displayed as a `ServiceCard`, similar to the results list. This screen also includes controls for sharing the pinboard and removing items from it.
