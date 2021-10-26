# WhoobeOne (whoobe-one-studio)

WhoobeOne is a free and opensource component visual builder for TailwindCSS (required 2.0 min).

You can create simple or structured components or even complete pages without coding but using the blocks criteria. Elements can be nested as per your design requirement.


## Online app 

[WhoobeOne](https://whoobe-one-studio.vercel.app/)

No login or email required. Free and opensource.

## Serverless App

WhoobeOne Studio doesn't require any server or database, as long as you can use without install it but just using the online version that is full working and that you can install on your desktop.
All data are in browser and refer to the url (http://localhost:8080) by default, thus means that if you clear all browser data or you switch to another browser, or you change the port when you open WhoobeStudio it will ask you to install the Library as it would be a first run.

### Important ###
**Always export the templates database if you want to have portability of your data. Deleting browser data will erase WhoobeOne Studio data**



## Features

- full in browser app, desktop app ready
- no server or database required
- create and design components based on TailwindCSS with no code
- add/edit any TailwindCSS utility adding/updating css/style of any element created
- realtime preview (laptop, tablet and smartphone)
- copy&paste component blocks
- duplicate component blocks
- add custom JS
- AlpineJS directives support
- GSAP animation support
- export/import components as JSON files
- save in browser DB (IndexedDB). Remember to backup your DB.
- create your own library DB (IndexedDB)
- ready to use templates library
- one click preset components templates tool
- export single page/component to whoobe-one-vite in order to deploy a full static purged page/component

## Getting Started

- Clone repository

- Create .env file and add the following

```
VUE_APP_FONT_FAMILIES=Alfa+Slab+One|Asap+Condensed|Abel|Alice|Alegreya|Amethysta|Archivo+Black|Barlow|Barlow+Condensed|Bungee+Inline|Expletus+Sans|Lora|Montserrat|Nunito+Sans|Oi|Open+Sans|PT+Sans|Roboto|Roboto+Condensed|Quattrocento|Raleway|Ultra|Yatra+One
```

- Dev command

```
npm run serve
```

- Build

```
npm run build
```

## Purge CSS

In order to build a full static web page/component with purged CSS you need to install the repo: 

[whoobe-one-vite](https:/github.com/swina/whoobe-one-vite)


### Vite Build Static Page

Using the Build option from the editor preview of any page, save the file as **whoobe.js** in the **./src** folder of whoobe-one-vite installation. 
The static page will be deployed in the **./dist** folder.

### tailwind.config.js

WhoobeOne extends some utility-first TailwindCSS with some extra classes and colors. If you plan to customize WhoobeOne with your own tailwind.config.js in order to correctly apply and purge CSS you must have the same tailwind.config.js used by ViteJS.


### Dev preview

```
npm run dev
```

or

```
yarn dev
```

### Build

```
npm run build
```

or

```
yarn build
```


## Info

This repo is still in alpha version and under development. Please follow all changes

