# Software Requirements for Scout

## 1. Introduction

This document outlines the software requirements for the Scout application. It details the system's interfaces, use cases, and data structures, providing a comprehensive overview of the application's functionality and technical design.

## 2. User Interfaces

The primary user interface is a web-based application, accessible through a modern web browser. The UI is composed of several key screens:

- **Homepage/Search Page:** This is the main entry point of the application. It features a search bar for keywords and location, along with a set of filters. A list of services is displayed, which updates as the user applies filters or performs a search.
- **Service Detail View:** When a user clicks on a service, a detailed view is presented, showing all information about that service, including its description, location, contact details, and schedule.
- **Pinboard:** A list of services that the user has "pinned." This view allows the user to see all their saved services in one place and share them via email.

## 3. External Interfaces

### 3.1. Outpost API

The Scout application is a client to the Outpost API, which provides all the service data. The application interacts with the following endpoints:

- **`GET /services`**: Fetches a list of services. It accepts numerous query parameters for filtering, such as:
    - `keywords`
    - `location`, `lat`, `lng`
    - `taxonomies`
    - `needs`
    - `accessibilities`
    - `suitabilities`
    - `min_age`, `max_age`
    - `page`, `per_page`
- **`GET /taxonomies`**: Fetches the available categories for filtering services.
- **`GET /suitabilities`**: Fetches suitability options for filtering.
- **`GET /send_needs`**: Fetches special educational needs and disabilities (SEND) needs for filtering.
- **`GET /accessibilities`**: Fetches accessibility options for filtering.

### 3.2. Google Maps API

The application uses the Google Maps API for:
- **Geocoding:** Converting user-entered locations into geographic coordinates.
- **Displaying Maps:** Showing the location of services on a map.

### 3.3. GOV.UK Notify API

The application uses the GOV.UK Notify service to send emails. This is used for the "share pinboard" feature. The interaction is handled by a serverless function hosted on Netlify.

## 4. Use Cases

### 4.1. Search for Services

- **Actor:** User
- **Description:** The user can search for services by entering keywords and/or a location. The list of services updates to show relevant results.

### 4.2. Filter Services

- **Actor:** User
- **Description:** The user can apply various filters to narrow down the list of services. Filters include:
    - Age range
    - Day of the week
    - Time of day
    - Taxonomies (categories)
    - Accessibility options

### 4.3. View Service Details

- **Actor:** User
- **Description:** The user can click on any service in the list to view its full details. This includes a detailed description, multiple locations with maps, contact information, and opening hours.

### 4.4. Add/Remove Services to/from Pinboard

- **Actor:** User
- **Description:** The user can add a service to their personal "pinboard" to save it for later. They can also remove services from the pinboard. The pinboard is persisted in the browser's `localStorage`.

### 4.5. Share Pinboard

- **Actor:** User
- **Description:** The user can share their pinboard with others by entering an email address. The system sends an email containing a link to a page that displays the services on the pinboard.

## 5. Data Structures

The application is front-end only and does not have its own database. It relies on the Outpost API for data and uses the browser's `localStorage` for the pinboard feature.

### 5.1. Service

A service is represented by a JSON object with the following structure (based on `cypress/fixtures/services.json`):

```json
{
  "id": 1,
  "name": "Service Name",
  "description": "A description of the service.",
  "url": "http://example.com",
  "min_age": 5,
  "max_age": 11,
  "locations": [
    {
      "id": 1,
      "name": "Location Name",
      "address_1": "123 Street",
      "city": "City",
      "postal_code": "PC1 2DE",
      "geometry": {
        "type": "Point",
        "coordinates": [-0.79, 51.81]
      }
    }
  ],
  "contacts": [
    {
      "id": 1,
      "name": "Contact Name",
      "title": "Role",
      "email": "contact@example.com",
      "phone": "01234567890"
    }
  ],
  "taxonomies": [
    {
      "id": 1,
      "name": "Category Name",
      "slug": "category-name"
    }
  ],
  "regular_schedules": [
    {
      "weekday": "Monday",
      "opens_at": "10:00",
      "closes_at": "17:00"
    }
  ],
  "send_needs": [],
  "cost_options": []
}
```

### 5.2. Pinboard

The pinboard is stored in the browser's `localStorage` as a simple JSON array of service IDs.

Example: `[1, 5, 12]`
