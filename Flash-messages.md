# Unobtrusive flash messages for Rails

##You have this option to render flash messages on the frontend:
### (For Bootstrap projects)

Declare a .unobtrusive-flash-container element somewhere on the page to contain the alerts, or Unobtrusive flash will choose the first .container or .container-fluid element on the page, or fall back to the body.

If you want the flash messages to disappear automatically, set this in your Javascript:

`UnobtrusiveFlash.flashOptions['timeout'] = 2000; // milliseconds`

You can config the resulting mapping classes like this:

`UnobtrusiveFlash.flashOptions.mapping.notice = 'success'`
