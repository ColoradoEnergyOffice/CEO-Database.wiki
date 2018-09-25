# Overview
Part of our desired functionality is to be able to pass data from any PO, Expenditure, or Travel request form onto an appropriate Payment form. This will reduce mistakes and aid users in the completion of forms. Zoho has the capability to pass data through by sending data stored in a table to a Zoho Page with an embedded form. For example, if a user creates a PO Request via the PO Request form the user can then perform a lookup of the created PO Request and send that data to a Payment Form that is embedded in a Zoho Page for submission.
## Functionality
### Parameters
The user must pass parameters from the stateless lookup form to the Zoho Page. In order to do this, the user must first define the parameters on the Zoho Page by doing the following:
1. Go into the Page Builder view of the Zoho Page being edited
2. Click on the Properties button (gear icon) in the upper right-hand portion of the Zoho Page
3. At the bottom of the Page Properties window that opens, click the Add Parameter link
4. Type in the parameter name
5. Click the Add link

These parameters are called via the URL link called by the submission of the stateless form. The format for calling parameters is: https://app.zohocreator.com/ryanharry/ceo-database/#Page:[PageName]?[Parameter1]=[Parameter1Value]&[Parameter2]=[Parameter2Value]...

[Parameter1], [Parameter2], ... are the parameters defined in the Zoho Page as described above. [Parameter1Value], [Parameter2Value],... are lookup values from the stateless form copied into the URL.

More to come...my brain hurts.