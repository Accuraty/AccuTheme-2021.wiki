_[ this is a mess and needs a clean-up and re-write, thought there is a ton of useful stuff on this page ]_

# FontAwesome, FontAwesome Pro, and 2sxc Icons

## Quick Overview

1. Adding FontAwesome (free)

2. Or FontAwesome Pro - _This covers ..._

3. Getting 2sxc to use FontAwesome Pro - _Like we did in PDEG_

> **Reminder**: [there is always a reminder, right?]


### 1. Adding FontAwesome

Similar to Fonts, use DnnCssInclude

Simple example using DnnJsInclude with a Kit:

```
<%-- FontAwesome Pro, Kits are managed here; https://fontawesome.com/kits 
- <script src="https://kit.fontawesome.com/c0d3fuzzee.js" crossorigin="anonymous"></script>
--%>
<dnn:DnnJsInclude
  FilePath="https://kit.fontawesome.com/807925797.js"
  ForceProvider="DnnFormBottomProvider"
  HtmlAttributesAsString="crossorigin:anonymous" 
  Priority="100"
  runat="server"
/>


<link rel="stylesheet" href="https://pro.fontawesome.com/releases/v5.15.3/css/all.css" integrity="sha384-iKbFRxucmOHIcpWdX9NTZ5WETOPm0Goy0WmfyNcl52qSYtc2Buk0NCe6jU1sWWNB" crossorigin="anonymous">

<%-- TypeKit
Can we use HtmlAttributeAsString yet? 
Worth reading; https://dnncommunity.org/forums/aft/286 
And there are DOCS; https://www.dnndocs.com/content/tutorials/client-resources
--%>
<dnn:DnnJsInclude 
  FilePath="https://use.typekit.net/xyx7khk.js"  
  HtmlAttributesAsString="crossorigin:anonymous" 
  Priority="100"
  runat="server" 
/>


```

### 2. Accuraty Owns a Full FontAwesome Pro Lisence

This allows us to use FontAwesome Pro fully in all our projects (yearly fee)...



### 3. 2sxc uses FontAwesome by default, but using Pro is much nicer

[ misc notes moved here, needs clean-up and rewrite... ]

Related: UI Field String, Font Icon Picker
https://github.com/2sic/2sxc/wiki/ui-field-string-font-icon-picker

To use FontAwesome Pro in 2sxc Icon pickers, see PDEG setup of Content-Types Link and Link-Addon. 
 
The field name is Icon

#### TEMP NOTES

Steps are something like
- get our FontAwesome Pro "kit" (js) correctly on the page (see the Wiki; Fonts, FontAwesome)
- stop 2sxc from loading the free version; in most versions (v3 to v11+) of the Content-App, this just means making a change to one of the (usually untouched) files... simply comment out the section that is including the icons in shared assets (in v11+ this is `[App:Path]/Shared/_Assets.cshtml`)
- check now to see that both of the above are true
- at this point, all usage (2sxc or other) of FA icons `<i class="fas fa-check"></i>` should be working
- now (optional but recommended) you need to configure the 2sxc Icon Picker UI so it allows you and the users to pick from the full Pro icon set 
- first step is to make sure you have /Accu in place; [Accu-Content-app](https://github.com/Accuraty/Accu-Content-app), more specifically that you have uploaded to the server the `/Accu/dist` folder which contains `/css/all.min.css` and the minimum needed `/webfonts` files.
-- in most cases this means (see screenclip below) that you just need to tell 2sxc to use a CDN sourced CSS file instead, e.g. `[App:Path]/Accu/dist/fontawesome-pro/css/all.min.css`
- to test that you are getting Pro icons, try "hospital-user" or "starship"

#### END OF TEMP NOTES

Note: this is what the Content App's default settings are for Link's Icon field:

![](media/2sxc-Link-Icons-cn3Wqp2qqb.png)


### X. other misc stuffs

Steps to add to a GitHub project Theme/OHS (see PDEG)

To get the assets in the project (node_modules), follow the Per-Project setup
https://fontawesome.com/how-to-use/on-the-web/setup/using-package-managers
 - add .npmrc
 - npm install …

Then your assets will exist (for that version) in 
[CLIENT_CODE] \Portals\_default\Skins\PDEG\node_modules\@fortawesome\fontawesome-pro
 
Copy the following
From	To
css/all.min.css	/Portals/0/2sxc/Content/dist/fontawesome-pro/css/all.min.css
webfonts/*	/Portals/0/2sxc/Content/dist/fontawesome-pro/webfonts/*


Steps in 2sxc for the Icon Picker, Go to the Content-Type with your "icon" field, go in to the Fields editor and open the General Settings for that field, scroll down to the bottom, Font-Icon Picker section.

Css Prefix	.fa-
Preview Css Classes	

Daniel's answer on StackOverflow tag 2sxc; "tricky"
https://stackoverflow.com/questions/60662445/how-do-i-configure-the-font-icon-picker-in-2sxc-with-fontawesome-5
 

### More and Miscellaneous

Don't forget FontAwesome has awesome sizers (like Bootstrap) for really big, beautiful icons... Example including larger Icons?

```
<i class="fa fa-car"></i>    << normal
<i class="fa fa-car fa-lg"></i>
<i class="fa fa-car fa-2x"></i>
<i class="fa fa-car fa-3x"></i>
<i class="fa fa-car fa-4x"></i>
<i class="fa fa-car fa-5x"></i>
```

#### How to update the FA-Pro version

In the project in vscode
CD to the project (theme) folder
> npm update @fortawesome/fontawesome-pro

Then redo the "Copy the following"


#### What about Accessibility?

https://fontawesome.com/how-to-use/on-the-web/other-topics/accessibility



W3 Schools has a nice "basics" page **with a lot of usage samples!**
https://www.w3schools.com/icons/fontawesome_icons_intro.asp

