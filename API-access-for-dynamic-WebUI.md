# Dynamic UI steps

This page describes how a dynamic WebUI should access the information from the database using dedicated API endpoints.

## 1. Transition from static to dynamic content

Currently, the dynamic WebUI built in ReactJS is only used on the content page. This page is called through the URL /<postal_code>/<city>/. This page is rendered using the content_react.html template:

`./pubsite/templates/content_react.html`

This template load the required webpack bundles and launch the dynamic application. The required context information is passed through a JavaScript dictionary attached to the `window` DOM element. This dictionary is called `props` and contains the following keys:

```javascript
window.props = {
    'content_uuid': '<content_uuid>',         // This is the unique ID of the content to load dynamically
    'react_mount': '<dom_element>',           // The DOM element where the dynamic content should be loaded
    'lang': '<lang>',                         // The current interface language ('en', 'de', 'fr' or 'it', defaults to 'en')
    'running-env': '<running_env>',           // The running environment name ('prod', 'pre-prod', 'dev', ...)
    'locize_api_key': '<locize_api_key>',     // Locize translation service API key
    'csrf_token': '<csrf_token>'              // CSRF token required by Django to call API
}
```

## 2. Get initial content

Once the dynamic UI is loaded, it can fetch the initial content that contains a list of businesses for the given location as well as all required information for an initial display. This is performed by calling :

`/content/<content_uuid>/`

This endpoint is only valid for 30 seconds after the last call to the static content.

## 3. Get details about a business

When the user wants to get more information about a business (by click the "[+] More" link), the UI can dynamically load a full record for the business at the following endpoint:

`/business/<business_pk>/`

# Long-term strategy

In the long-term, the stayhome.ch system should be composed of the following components:

* A backend system running Django and exposing:
  * API endpoints for other components
  * A private Django administration UI to manage the UI
  * A private Contribute section to manage content (using the API)
* A synchronization agent in charge of the crawling of external data-sources and the importation as requests through the API
* A dynamic UI based on client-side rendering like Angular, React or any other. This UI will fetch data though the API endpoints and will be served using it's own infrastructure.
