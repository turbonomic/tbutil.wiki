# Using TbUtil 3.0j With SSO Authentication.

*Last updated: 29 Mar 2023*

Turbonomic can be configured to use SSO for authentication via the "SAML" protocol. This option delegates parts of the login process to an external identity provider system (an IDP). This is very UI-centric, and poses problems to client tools other than browsers that need REST API access.

In many cases, however, there are a few possible ways around this challenge.
- Using a local user (recommended).
- Using the JSESSIONID cookie, captured from a browser.
- Scripted login using ChromeDP.

These are explained in detail below.

## 1: The easy way - use a "local" user (highly recommended)

If you need to use tbutil or tbscript with a Turbonomic or CWOM instance that is configured for SSO, the easiest thing to do is to define a "local" user that tbutil will use. In cases like the TAR (Turbonomic Adoption Report) this user can be deleted after use, and so can be considered to be temporary.

This is done using the following approach.
- Login in to the Turbonomic or CWOM UI as a user with administrator rights.
- Navigate to the **Settings** menu, and then to the **User Management** page.
- Click on "NEW LOCAL USER".
- Create the new user. Note that some use cases (such as hot/warm and TAR) need the user to be an Administrator (not a "Site Administrator").
- Now you can configure the user to tbutil using "tbutil save credentials" or "tbutil save local credentials" as 
  appropriate. If the instance of Turbonomic is configured for SSO, the following will be displayed..
  > ```
  > This instance is configured for SSO authentication
  >
  > Please refer to https://github.com/turbonomic/tbutil/wiki/SSO
  >
  > Do you wish to:
  > 1: use a defined 'local' Turbonomic user
  > 2: specify the JSESSIONID
  > Enter 1 or 2:
  > ```
- Select option 1 and continue to enter the user name and password for the user.


## 2: Another, harder way - use the JSESSIONID cookie

If there are good reasons not to create a user as above, the other approach is to log in to the UI, capture the JSESSIONID cookie and pass that to tbutil.

But please note that __this may not be the ideal approach__ for your use case because the cookie can expire (meaning 
you will have to repeat the process) for a number of reasons outside our control, including (but not limited to)..

- The SAML identity provider can force it to expire after a configured time.
- Turbonomic itself can expire the cookie after a period of inactivity.
- If the Turbonomic API POD restarts for what ever reason, the cookie will no longer be valid.

The steps needed to obtain and configure the cookie to tbutil are listed below.

> _Note that the technique for getting the required cooking string is different for different browsers. I've documented the ones
> I have access to below, but other browsers (or versions) might well need stightly different approaches._

- Log in to the Turbonomic UI with the user account that you will use to run the tbutil tool. This will often need to be "administrator" or another account with admin rights.
- Wait for the home screen to be displayed.
- Capture the JSESSIONID (see the notes below for instructions for different browsers).
  - Note that the JSESSIONID you capture may expire - so don't delay in completing the steps that follow. 
- Now configure tbutil using the command "tbutil save credentials" or "tbutil save local credentials" as appropriate. If the instance of Turbonomic is configured for SSO, the following will be displayed..
  > ```
  > This instance is configured for SSO authentication
  >
  > Please refer to https://github.com/turbonomic/tbutil/wiki/SSO
  >
  > Do you wish to:
  > 1: use a defined 'local' Turbonomic user
  > 2: specify the JSESSIONID
  > Enter 1 or 2:
  > ```
- Select option 2
- Enter or paste the JSESSIONID string that you captured earlier.
- If you get that right, then tbutil will report success.
- Now: CLOSE the browser (**important**: do NOT use the UI's Log-out icon - that will invalidate the JSESSIONID that 
  you have just configured).

### 2.1: Getting the JSESSIONID cookie - Chrome or Chromium

1. Log in to the Turbonomic instance using the user account that you want to allow TbUtil to use. This will 
   usually involve being redirected to the IDP (IDentity Provider) login page.
1. Wait for the Turbonomic home screen to finish loading.
1. Click on the small grey padlock icon (or the red exclamation mark icon) to the left of the URL at the top of the 
1. Select the "Cookies" option from the drop-down menu that appears.
1. Select the "Allowed" tab if it isn't already selected.
1. Open the folder with the name hostname of your instance by clicking the triangle to it's left.
1. Open the "Cookies" folder to reveal the list of cookies used.
1. Click on the name "JSESSIONID".
1. You should now see at least the following fields (the box containing them may need to be scrolled to see them all)..
   - Name: "JSESSIONID"
   - Content: a long string
1. Right-click on the string to the right of the prompt "Content" and choose the option "Select All".
1. Right-click on the string again and choose "Copy".
1. Click on the "Done" button.

Now the JSESSIONID string is ready to be pasted into the tbutil prompt, or a notepad, or similar.

### 2.2: Getting the JSESSIONID cookie - Firefox

1. Log in to the Turbonomic instance using the user account that you want to allow TbUtil to use. This will
   usually involve being redirected to the IDP (IDentity Provider) login page.
1. Wait for the Turbonomic home screen to finish loading.
1. Right-click anywhere on the page and select the "Inspect" option from the popup menu. This will bring up the 
   developer tools window or panel.
1. Select the "Storage" tag in the window or panel that just appeared (you may need to use the ">>" icon to reveal 
   the tag if the window is narrow).
1. Open the "Cookies" folder on the left hand side of the window by clicking on the little triangle beside it.
1. You should now see a table with at least one row. The row of interest is the one with the 
   word "JSESSIONID" in the "Name" column.
1. Double-click on the string in the "Value" column of that row. The row should be selected by this, and the string 
   value highlighted ready to be editted.
   - Do NOT change the value, but..
   - Right-click on it and select "Copy" (or press Control-C)
   - Then press the ESC key.
1. Close the developer tools window/panel using the "X" icon in the corner.

Now the JSESSIONID string is ready to be pasted into the tbutil prompt, or a notepad, or similar.

### 2.3: Getting the JSESSIONID cookie - MS Edge

1. Log in to the Turbonomic instance using the user account that you want to allow TbUtil to use. This will
   usually involve being redirected to the IDP (IDentity Provider) login page.
1. Wait for the Turbonomic home screen to finish loading.
1. Right-click anywhere on the page and select the "Inspect" option from the popup menu. This will bring up the
   developer tools window or panel.
1. Select the "Application" tag in the window or panel that just appeared (you may need to use the ">>" icon to reveal
   the tag if the window is narrow).
1. Open the "Cookies" folder on the left hand side of the window by clicking on the little triangle beside it, and 
   then the sub-folder with the instance's host name.
1. You should now see a table with at least one row. The row of interest is the one with the
   word "JSESSIONID" in the "Name" column.
1. Double-click on the string in the "Value" column of that row. The row should be selected by this, and the string
   value highlighted ready to be editted.
   - Do NOT change the value, but..
   - Right-click on it and select "Copy" (or press Control-C)
   - Then press the ESC key.
1. Close the developer tools window/panel using the "X" icon in the corner.

Now the JSESSIONID string is ready to be pasted into the tbutil prompt, or a notepad, or similar.


### 2.4: Keeping the cookie fresh

When using the JSESSIONID cookie approach, it is important to bear in mind that the cookie may be expired by the IDP and that this is likely to be outside our control.

In some installations, it is possible that repeatedly using the connection will keep the cookie "fresh", But that wont prevent it expiring if/when the API pod is restarted or the IDP forces a log-out after a time. One approach to this is to arrange for a script to call "tbutil ping -user" every minute or so in a loop.


## 3: Yet another way: Scripted with ChromeDP

If the IDP's login workflow does not include any bot-blocking features (such as requiring you to copy text from an image), then it **may** be possible that a script could be devised to perform a login using a headless Chrome browser and the Tbutil ChromeDP plugin. If so, then this would allow the JSESSIONID to be obtained automatically.

It is not possible to provide a generic script for this because of the need to understand the details of the structure of the login page and all the possible paths through the process.

If you would like to discuss this possibility, then speak to your IBM (Turbonomic) field team.
