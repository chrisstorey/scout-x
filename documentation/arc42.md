# Arc42 Documentation for Scout

This document provides a comprehensive overview of the Scout application's architecture, following the Arc42 template.

## 1. Introduction and Goals

Scout is a simple, API-driven front-end for local authority service directories and local offers. It is designed to be a client-rendered React application that provides a user-friendly interface for citizens to find and learn about local services.

The primary goals of the application are:
- To provide an easy-to-use interface for searching and filtering local services.
- To be easily configurable and themeable for different local authorities.
- To be deployable to modern static hosting platforms like Netlify.
- To consume data from any API that adheres to the Open Community standard.

## 2. Constraints

The project operates under the following constraints:
- **Technology Stack:** The application must be built using React and `create-react-app`.
- **Deployment:** It is intended for deployment on static hosting providers, with some features (like email notifications) relying on Netlify Functions.
- **Backend API:** The application is designed to work with an external API (like Outpost) and does not have its own database.
- **API Standard:** The backend API is expected to follow the Open Community standard.
- **State Management:** For features like the "pinboard," client-side storage (`localStorage`) is used, meaning no user data is persisted on a server.

## 3. Scope and Context

The system's scope is the front-end user interface.

**Internal Components:**
- **Web Application:** The React-based single-page application that users interact with.

**External Dependencies:**
- **Outpost API:** The primary source of service data.
- **Google Maps API:** Used for displaying maps and location-based features.
- **GOV.UK Notify:** Used for sending email notifications.
- **Netlify:** The recommended hosting platform, required for serverless functions.

## 4. Solution Strategy

The solution strategy is to create a highly decoupled front-end application that can be easily adapted for different data sources and branding.

- **Decoupling:** The front-end is completely separate from the back-end, communicating only through a defined API.
- **Configurability:** The application is configured through environment variables, allowing for easy customization of API endpoints, themes, and other settings.
- **Theming:** The look and feel of the application can be changed by selecting a theme, which is defined in a separate set of files.

## 5. Building Block View

The application is structured into several key directories:

- **`src/components`:** Contains reusable React components that make up the user interface.
- **`src/lib`:** Houses the application's core logic, including API communication (`api.js`), data helpers, and utility functions.
- **`src/themes`:** Contains different themes for the application. Each theme has its own set of variables and assets.
- **`src/contexts`:** Manages global state using React's Context API (e.g., for alerts, Google Maps, and the pinboard).
- **`functions`:** Contains the serverless functions for features like sending emails.

## 6. Runtime View

At runtime, the application behaves as follows:
1.  The user accesses the application in their browser.
2.  The React application initializes and fetches service data from the Outpost API.
3.  The user can search, filter, and browse services. All data manipulation and filtering happens on the client side.
4.  The user can add services to a "pinboard," which stores the service IDs in the browser's `localStorage`.
5.  If the user chooses to share their pinboard, a Netlify function is triggered to send an email via GOV.UK Notify.

## 7. Deployment View

The application is designed for static hosting. The deployment process is as follows:
1.  The `npm run build` command is executed, which creates a production-ready build of the application in the `/build` directory.
2.  This `build` directory is then deployed to a static hosting provider like Netlify.
3.  Environment variables must be configured on the hosting platform to ensure the application connects to the correct API and services.

## 8. Cross-cutting Concepts

- **Theming:** The application's appearance is managed through a theming system. A theme is selected via the `REACT_APP_THEME` environment variable.
- **Configuration:** All external services and application settings are configured through environment variables, as detailed in the `README.md`.
- **API Communication:** All interactions with the backend are handled by the `src/lib/api.js` module.

## 9. Design Decisions

- **Client-Side Rendering:** The choice of a client-rendered React application makes it highly portable and easy to deploy.
- **`localStorage` for Pinboard:** Using `localStorage` simplifies the pinboard feature by avoiding the need for a server-side database and user accounts. This comes with the trade-off that the pinboard is not persistent across devices.
- **Serverless Functions for Email:** Using Netlify Functions for sending emails allows the application to remain "serverless" while still providing basic backend functionality.

## 10. Quality Requirements

- **Usability:** The application should be simple and intuitive for non-technical users.
- **Performance:** As a client-rendered app, it should be fast and responsive.
- **Configurability:** It must be easy for a local authority to configure and deploy their own instance of the application.

## 11. Risks and Technical Debt

- **Beta Software:** The `README.md` explicitly states that this is beta software, which implies there may be bugs or incomplete features.
- **Dependency on External Services:** The application is tightly coupled to the availability and performance of external services like the Outpost API and Google Maps.
- **Browser Compatibility:** As a modern React application, it may not be compatible with older web browsers.

## 12. Glossary

- **Scout:** The name of this front-end application.
- **Outpost:** The backend service that provides the service directory data via an API.
- **Pinboard:** A feature that allows users to save a list of services in their browser.
- **Open Community Standard:** A data standard for publishing information about local community services.
- **Netlify Functions:** Serverless functions used for backend tasks like sending emails.
