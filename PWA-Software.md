During this phase I worked with JavaScript, HTML, CSS to build PWAs (Progressive Web Applications)

# Exercises:
## Starter PWA:
A basic PWA to get familiar with the technology. it includes: 
- Web Manifest which is a JSON file that defines how the web-app should be treated as an installable application, including the look and feel within the system. [(Link)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/manifest.json#L2-32)  
- Service Worker, which is a fundamental part of PWAs, as they enable fast loading, offline access with caching [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/service-worker.js#L6-13) & [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/service-worker.js#L22-29), and Push Notification [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/service-worker.js#L43-56), in order to the service worker to do its job, it needs to be installed first in the browser which will happen automatically, and then activated, we can listen to different events in its lifecycle to validate if its working and trigger certain functionality at the appropriate time [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/service-worker.js#L22-43)
- basic HTML page with a link to the manifest [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/index.html#L8) and the a JavaScript file which registers the service worker [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/index.html#L35)
- JavaScript file that registers the service worker [here](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/js/index.js#L14-28), and allow the user to subscribe to the Push Notification service, by first checking for permission [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/js/index.js#L31-35), and if it was granted it registers the user in the backend system [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/js/index.js#L31-47)
- Backend system consisting of saveSubscription.php which saves the subscribers to JSON file [(here)](https://git.fhict.nl/I407846/smartmovile-sem4/-/blob/main/PWA/starter-app/ui/data/saveSubscription.php)

# Main Project:
## Safety App Prototype:
- Web Manifest which is a JSON file that defines how the web-app should be treated as an installable application, including the look and feel within the system [(here)](https://git.fhict.nl/I407846/safetyapp-prototype/-/blob/master/public/manifest.json)
- A basic HTML page with an SOS button and link to a JS file [(here)](https://git.fhict.nl/I407846/safetyapp-prototype/-/blob/master/public/index.html)
- A JS file which adds a click event to the SOS button, and sends the request to the backend to be handled [(here)](https://git.fhict.nl/I407846/safetyapp-prototype/-/blob/master/public/js/index.js#L33-50)
- A Node.JS file that uses the Twilio API to send an SOS to the user's emergency contact when the user clicks the button in the frontend [(here)](https://git.fhict.nl/I407846/safetyapp-prototype/-/blob/master/backend/sendSms.js)

## BeSafe Application:
- Web Manifest which is a JSON file that defines how the web-app should be treated as an installable application, including the look and feel within the system [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/manifest.json)

- Service Worker, which is a fundamental part of PWAs, as they enable fast loading, offline access with caching [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/service-worker.js#L6-43)

- JavaScript file that registers the service worker [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/index.js#L11-29)

- map.html file, which has a div that map will be rendered in [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/html/map.html#L34-36), the UI to interact with it [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/html/map.html#L38-60), and a link to JQuery and Google maps API [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/html/map.html#L69-72)

- map.js which initializes the map and prepares the markers [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L28-56). It also allows users to click on the map to select a starting point, a destination point and way points [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L67-84) and to click on a button to show their current location on the map [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L257-278). After the user selects a route, they can view it by clicking on the show route button [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L60-62), the route is then calculated and displayed on the map [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L87-105).
The user can also specify maximum allowed distance from the route [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L289-293). After that, the user can click on the start trip button [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L288-297) and the app will start tracking their location while moving [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L142-154) and constantly check if the user is further away from the route than their earlier specified maximum distance [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L157-188), if so the app will automatically send an SOS message to their contact with their current location [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L190-198).
The user can indicate their safe arrival by clicking on the arrived button [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/map.js#L299-312)

- sos.html file with navigation buttons [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/html/sos.html#L17-28), an SOS button [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/html/sos.html#L30-32) and link to jQuery, a JS file [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/html/sos.html#L35-37)
and a link to the manifest [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/html/sos.html#L8)

- sos.js file that adds an event listener to the sos button and when clicked call a function that in turns sends the request to the backend [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/sos.js#L1-6)

- sendSos.js file that sends the SOS message along with the user's current location to the Node backend system [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/frontend/js/sendSos.js#L1-18)

- A Node.JS file that uses the Twilio API to send an SOS to the user's emergency contact along with their location [(here)](https://git.fhict.nl/I407846/besafe-pwa/-/blob/main/backend/sendSms.js#L8-32)