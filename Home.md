# Win IT Toolkit Using PowerShell GUI Scripting

This is toolkit only works on Active Directory Admin PCs (make sure you have RSAT installed link below - or add via Optional Features for Win 11) - You need to have at least Domain Administrator privileges. 

[Microsoft Windows 10 RSAT Download](https://www.microsoft.com/en-us/download/details.aspx?id=45520)

## Install

The shortcut file properties are: 

``
%SystemRoot%\system32\WindowsPowerShell\v1.0\powershell.exe -WindowStyle Hidden -File "C:\Win IT Toolkit\Win AD IT Toolkit.ps1"
``

The toolkit uses Explorer++ as an alternative File Explorer due to various different problems there is with Windows File Explorer.  Make sure you have downloaded Explorer++ from [Explorer++ Download](https://explorerplusplus.com/download).  And created an Exp++ directory under the main file directory see below.

If you want change the locations of the toolkit and Explorer++ just change these two lines in the file Win AD IT Toolkit.ps1

``
$pathExplorerPlus = "C:\Win IT Toolkit\Exp++"
``

``
$pathToolkit = "C:\Win IT Toolkit"
``

## The GUI

Screenshot of the entire GUI is shown below.  The bulk of the buttons have a helpful tool tip if you hover the mouse over the button.

![](http://oneyearmuse.wikidot.com/local--files/tech-powershell-winadtoolkit/toolkit.jpg)

## User Info

The User Info panel pulls user account data from onsite Active Directory using Active Directory PowerShell modules (installed with RSAT see above).  To pull information for a user just put in their username and press return or enter and it will check to see if the user exists and pull the information.  If you do not know the username you can put in a partial name and click on the Wildcard Search button and select from down box, once selected press the * button to pull the details.  You can also search via the user's email address (if your site puts that information into Active Directory) by putting it into the email address box and clicking on Email Search.

This data is read only you cannot update it.

![](	http://oneyearmuse.wikidot.com/local--files/tech-powershell-winadtoolkit/users.jpg)

### User Actions

The User Actions panel allows you to reset the password of the user either pre-expired or not (use the VPN Password button).  The next version I will do it all in one button.  You can also unlock the account, get the user's groups and also get the user's OU.  Lastly you can add security groups to the user.

## PC Info

When you type in the hostname and press return or enter it will pull the PC information.  However if you do not press return or enter you can press the buttons in the PC Actions section without waiting for it to pull the PC information every time.  The PC Info panel is read only information.  This function can error when the PC is very low is C drive space.

## PC Actions

The PC Actions buttons should be obvious from the labels and the tool tips.  The C$ button opens the C$ share of the remote PC using Explorer++.

## Admin Tools

The Admin Tools will run under your Admin account as long as you have opened the Toolkit under your Admin Account.  This way you can open all the usual tools from one place instead.  

## Output Panel

Shows what is happening and hopefully it should catch any errors that occur.  It will automatically scroll for you.

You can clear the Output Panel by clicking the box at the bottom of the screen.  The same applies to the User and PC boxes at the top of screen.

## Always Off

This sets the GUI to be always on top or not, the default is off.
