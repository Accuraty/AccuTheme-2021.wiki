# Welcome to the AccuTheme wiki!

## NVM is your friend

Most projects (including this one) need **Node Version Manager (NVM)** nowadays. Please see the [One-time NVM setup instructions](./NVM) [WIP]. As of Mar 2023, **Node v16.19.1 LTS** is the recommended choice.

## How do I...

### [Add brand/client colors and get Bootstrap using some of them?](./Colors) [WIP]

### [Add the brand fonts and get Bootstrap using them?](./Fonts) [Updated Apr 2021]

### [Common Examples of Adding JS and CSS stuff in _preheader.ascx](./Resources) [WIP]

### [Using Icons/Sprites - Bootstrap and FontAwesome supported](./Icons) [WIP]

### [FontAwesome big ol' buncho notes](./FontAwesome) [draft]

### [2sxc Collaboration Notes and Module-level SASS/SCSS Handling](./2sxc) [draft]

### Add back the EasyDNNnews (EDN) templates that were removed in early 2021?
> We made a [Release with the tag: EDN](https://github.com/Accuraty/AccuTheme-2021/releases/tag/EDN)

### Add or update the favicon? 
> Open the [`.env`](./../blob/main/.env) file in the project root, read.

### Change or update the Start, Build, Package, and other Gulp Tasks?
> These are [Gulp Tasks and documented here](./GulpTasks).

stop

### Mime Types should NOT exist in the DNN web.config file

We set them correctly on the server via IIS MIME Types (via the MMC). The following servers were updated (perfect) as of 20231016 by JRF: DS3456, DS2035, DS2030, WEBSVR4

#### Verified Modern Mime Types to add in IIS (or Apache) 

Note: 
- below are correct as of 20231015 JRF
- below are the common ones missing in IIS 8/9/10+ that we run in to in our (DNN) projects
- its always okay to add or update to match this list (and you should)

VERIFIED AND CORRECT MIME TYPES:
- .js    = text/javascript
- .svg   = image/svg+xml
- .webmanifest = application/json
- .webp  = image/webp
- .woff  = font/woff
- .woff2 = font/woff2

#### END OF MIME TYPES

#### Notes:
- WIP stands for Work In Progress
- In late 2021 JDT worked thru a deep dependencies update
- You can help improve this Wiki, share what you learn and figure out!

<hr>

##### How to edit this Wiki locally?
- Git Clone the repo to a new local project **ADDING .wiki.git**
- If you use a Branch, to make them visible you must merge your branch INTO main (see image below)
- [Read the docs here](https://docs.github.com/en/github/building-a-strong-community/adding-or-editing-wiki-pages)

![image](https://user-images.githubusercontent.com/653301/222974799-e470b4f6-e166-43c4-a19c-96d2e2959f9f.png)
