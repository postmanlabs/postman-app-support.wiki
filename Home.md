Postman helps you be more efficient while working with APIs. Postman is a scratch-your-own-itch project. The need for it arose while one of the developers was creating an API for his project. After looking around for a number of tools, nothing felt just right. The primary features added were a history of sent requests and collections. A number of other features have been added since the initial release. Here is a small list.

### Features
- Compact layout
- HTTP requests with file upload support
- Formatted API responses for JSON and XML
- HATEOS support
- Image previews
- Request history
- Basic Auth and OAuth 1.0 helpers
- Autocomplete for URL and header values
- Key/value editors for adding parameters or header values. Works for URL parameters too.
- Use environment variables to easily shift between settings. Great for testing production, staging or local setups. 
- Keyboard shortcuts to maximize your productivity
- Use collections to organize requests.
- Document requests inside collections. You can even store entire HTML notes. Postman uses Bootstrap so you can use it too to style your notes. 
- Download and share collections with your team of developers.

### Learn more
1. [Creating and sending requests](https://github.com/a85/POSTMan-Chrome-Extension/wiki/Creating-and-sending-requests)
2. [Environments](https://github.com/a85/POSTMan-Chrome-Extension/wiki/Environments)
3. [Collections](https://github.com/a85/POSTMan-Chrome-Extension/wiki/Collections)
4. [Proxy](https://github.com/a85/POSTMan-Chrome-Extension/wiki/Postman-Proxy)

### Testing
Chrome has disabled externally hosted crx files so I can not give a link to the extension. To install Postman without the Chrome Web Store:

1. Checkout the repository code from https://github.com/a85/POSTMan-Chrome-Extension
2. Go to Tools > Extensions inside Chrome by clicking on the wrench icon on top right.
3. Select "Load unpacked extension"
4. Select the "chrome" folder with manifest.json in it's root
5. Postman will be installed as a developer extension. The installation from the Chrome Web Store will remain independent.