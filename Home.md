# Wiki[&para;](#Wiki)

Currently these modules are only available via the Repository.  You will want to navigate to the trunk/UserControls folder and download the .ascx and .ascx.cs files, you can ignore the .ascx.designer.cs files as they are only needed during development in Visual Studio.

# Modules[&para;](#Modules)

## Address Editor[&para;](#Address-Editor)

This module strives to provide a better interface for quickly editing addresses in a family. It provides three basic modes for editing. One is "one-by-one" editing where you can update a single person's address. The second mode is the ability to "swap" addresses by switching the address type instead of re-entering the whole address (for example, if an address was entered as a PO Box, but later discovered to be the Main/Home address you can simply switch the address type and save). The final mode is akin to a "bulk update", where you can select all/some individuals in the family and bulk update one of their address types to a new value.

### Installation[&para;](#Installation)

Head over to the files section and download the latest AddressEditor.zip file.  Inside will be an SQL install script to create the stored procedure needed by the person details page. The module.xml contains the arena module import file that you can use on the Modules page to import the module (if that does not work, for example if IIS hangs during that operation, the individual files are included as well for manual installation/registration).

After installing the files you will need to create a page, with appropriate security permissions, that contains the new HDC Address Editor module. This module does not provide different security levels, if they can view the page they have permission to edit as well. This page should be invisible in the menu as navigating directly to it will do nothing but confuse the user. There are 2 module settings you will want to set. The **Main Address** setting should be set to the Main/Home Address type. **Previous Address** should be set to the Previous Address type in your system. Basically, during the bulk update process if they update the **Main Address** and there is already an address in that field it will be moved to the **Previous Address** field(s) automatically for each person updated.

Now you need to create a new _HTML From Stored Procedure_ module on your **Home -> Membership -> White Pages -> Person Detail -> Individual Information** page. Set the settings as indicated in the screenshot below. You will need to change the @pageid= parameter to the page number of the page you created in the previous step. Once you are done refreshcache.

![](https://raw.githubusercontent.com/RefreshCache/arena-hdc-miscmodules/downloads/misc/AddressEditorModuleConfig.png)

You should now have a new _(Edit Family Addresses)_ link in the header to the Address section.

## Build Arena Sandbox[&para;](#Build-Arena-Sandbox)

Don't download this.  You don't want it.  It will confuse you.  It will make no sense to you.  This is a special module designed for use on the RefreshCache server.

## Channel View Xslt[&para;](#Channel-View-Xslt)

This module is used in conjunction with the podcast system built into Arena. It allows you to process and display a channel's topics via an Xslt file. A sample file is available in the Repository under the XSLT folder and is called MediaLibrary.xslt. The XSLT elements are:

*   topics
  *   topic (multiple topic elements can and will exist in the xml stream)
    *   id - TopicId
    *   title - Title of the topic
    *   count - Number of items in this topic
    *   imageguid - The GUID for the image of this topic
    *   description - The Description which is associated with this topic
    *   channelid - The channel Id this topic belongs to
    *   activecount - The number of active items in this topic
    *   active - Integer value (0 or 1) specifying if this topic is active or not

## Force Logout[&para;](#Force-Logout)

This is a very simple module. It forces a user to logout (by doing it automatically for them) and then redirects them to the page specified in the module setting. It is very useful on public kiosks to place this module at the end of the process so that a user does not accidentally stay logged in when they shouldn't.

## My Attributes[&para;](#My-Attributes)

This module pulls a person's attributes and presents them to the user for entry. At this time only YesNo attributes are supported, sorry. The user is presented with the selected attributes and can check and un-check as they desire and then click Save.

## New Account[&para;](#New-Account)

This is a custom modification to the standard New Account module delivered by Arena. It changes the behavior to not allow the user to pick a username and instead gives them a username automatically. It defaults to their full name and if that is taken begins appending a numerical value until it finds a username that is available.

## Self Join Tags[&para;](#Self-Join-Tags)

Allows a user to join themselves to specified tags. The tags are chosen by entering a module setting which specifies the parent tag. All direct child tags of that parent are then given to the user as check-boxes which they can select. Upon submission the user will be joined to the selected tags and then redirected to a pre-specified page.

## Show Promotion[&para;](#Show-Promotion)

This module allows you to display, via XSLT, a specific promotion wether it is approved or not. We use this module to display 5 specific promotions in a very custom way to the user on our website. We did this because we needed a brain-dead easy way for the secretaries to update the information weekly without them having to understand how to do it and not mess up the formatting we specified. The promotion ID and XSLT file are specified as module settings. The XSLT is defined below:

*   promotion
  *   item
    *   id - Promotion Request ID number
    *   title - Promotion Title
    *   summary - Web Summary
    *   details - Web Details Text
    *   summaryImageUrl - "CachedBlob.aspx?guid=nnnnn", image for the Web Summary
    *   detailsImageUrl - "CachedBlob.aspx?guid=nnnnn", image for the Web Details Text

## Sql Via Xslt[&para;](#Sql-Via-Xslt)

Executes a query (currently only queries are supported, not stored procedures) and allows you to format the results via XSLT. Currently a single special expression is supported.  `@PersonID`@ is replaced the the Person Id of the currently logged in user. If no user is currently logged in then it is replaced with the value -1. The XSLT is defined below:

*   sql
  *   fields
    *   field (Repeated element) - Contains the name of the sql result column at the relative index.
  *   rows
    *   row
      *   ColumnName - The element name will match the SQL result column name, the value of the element will be the value of the result at the row/column.

The Sql Via XSLT module can also be used to create some pretty useful [[Charts]].

## UserLogin[&para;](#UserLogin)

This is a customized .ascx of the standard UserLogin.ascx file. It simply modifies the actual displayed content of the page.