# Ex08 Event Registration Web Application
## Date:18/12/2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
homepage:
index.html:

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<button class="button" ><div class="text-wrapper" >LOGIN</div></button>
</body>
</html>

globals.css:
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter";
  src: local("Inter");
}

style.css:
.button {
  all: unset;
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--size-space-200);
  padding: var(--size-space-300) var(--size-space-400) var(--size-space-300)
    var(--size-space-400);
  position: relative;
  background-color: var(--iris-100);
  border-radius: var(--size-radius-200);
  overflow: hidden;
  border: 2px solid;
  border-color: var(--color-border-brand-default);
}

.button .text-wrapper {
  position: relative;
  width: fit-content;
  margin-top: -2px;
  font-family: var(--single-line-body-base-font-family);
  font-weight: var(--single-line-body-base-font-weight);
  color: var(--fuschia-60);
  font-size: var(--single-line-body-base-font-size);
  letter-spacing: var(--single-line-body-base-letter-spacing);
  line-height: var(--single-line-body-base-line-height);
  white-space: nowrap;
  font-style: var(--single-line-body-base-font-style);
}

styleguide.css:
:root {
  --iris-100: rgba(93, 95, 239, 1);
  --fuschia-60: rgba(252, 221, 236, 1);
  --single-line-body-base-font-family: "Inter", Helvetica;
  --single-line-body-base-font-weight: 400;
  --single-line-body-base-font-size: 16px;
  --single-line-body-base-letter-spacing: 0px;
  --single-line-body-base-line-height: 100%;
  --single-line-body-base-font-style: normal;
  --size-space-200: 8px;
  --size-space-400: 16px;
  --size-space-300: 12px;
  --size-radius-200: 8px;
  --color-border-brand-default: var(--color-primitives-brand-800);
  --color-primitives-brand-800: rgba(44, 44, 44, 1);
  --color-primitives-brand-100: rgba(245, 245, 245, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-border-brand-default: var(--color-primitives-brand-800);
}

[data-color-mode="SDS-dark"] {
  --color-border-brand-default: var(--color-primitives-brand-100);
}

registerpage:
index.html:

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="image" src="img/image-4.png" />
<div class="text-wrapper" >FILL THE DETAILS</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<button class="button" ><div class="button-2" >SUBMIT</div></button>
<div class="text-wrapper-2" >NAME:</div>
<div class="text-wrapper-3" >REF. NO:</div>
<div class="text-wrapper-4" >DEPARTMENT:</div>
<div class="text-wrapper-5" >EVENT:</div>
<div class="text-wrapper-6" >YEAR:</div>
<div class="text-wrapper-7" >MOBILE NO:</div></div>
</body>
</html>

globals.css:
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Jaini Purva-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Jaini Purva-Regular";
  src: local("Jaini Purva-Regular");
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter";
  src: local("Inter");
}

style.css:
.iphone-pro {
  background-color: #ffffff;
  border: 1px solid;
  border-color: #ffcb00;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 402px;
  height: 874px;
  aspect-ratio: 0.67;
  object-fit: cover;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 19px;
  left: 29px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #c26615;
  font-size: 64px;
  letter-spacing: -0.7px;
  line-height: 96px;
  white-space: nowrap;
}

.iphone-pro .rectangle {
  top: 130px;
  height: 38px;
  position: absolute;
  left: 42px;
  width: 293px;
  background-color: #c26615;
}

.iphone-pro .div {
  top: 204px;
  height: 35px;
  position: absolute;
  left: 42px;
  width: 293px;
  background-color: #c26615;
}

.iphone-pro .rectangle-2 {
  top: 279px;
  height: 34px;
  position: absolute;
  left: 42px;
  width: 293px;
  background-color: #c26615;
}

.iphone-pro .rectangle-3 {
  top: 347px;
  height: 35px;
  position: absolute;
  left: 42px;
  width: 293px;
  background-color: #c26615;
}

.iphone-pro .rectangle-4 {
  top: 417px;
  height: 33px;
  position: absolute;
  left: 42px;
  width: 293px;
  background-color: #c26615;
}

.iphone-pro .rectangle-5 {
  top: 478px;
  height: 36px;
  position: absolute;
  left: 42px;
  width: 293px;
  background-color: #c26615;
}

.iphone-pro .button {
  all: unset;
  box-sizing: border-box;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--size-space-200);
  padding: var(--size-space-300);
  position: absolute;
  top: 562px;
  left: 145px;
  background-color: var(--iris-100);
  border-radius: var(--size-radius-200);
  overflow: hidden;
  border: 1px solid;
  border-color: var(--color-border-brand-default);
}

.iphone-pro .button-2 {
  position: relative;
  width: fit-content;
  margin-top: -1px;
  font-family: var(--single-line-body-base-font-family);
  font-weight: var(--single-line-body-base-font-weight);
  color: var(--fuschia-60);
  font-size: var(--single-line-body-base-font-size);
  letter-spacing: var(--single-line-body-base-letter-spacing);
  line-height: var(--single-line-body-base-line-height);
  white-space: nowrap;
  font-style: var(--single-line-body-base-font-style);
}

.iphone-pro .text-wrapper-2 {
  position: absolute;
  top: 123px;
  left: 69px;
  width: 137px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: -0.35px;
  line-height: 48px;
}

.iphone-pro .text-wrapper-3 {
  position: absolute;
  top: 191px;
  left: 62px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: -0.35px;
  line-height: 48px;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-4 {
  position: absolute;
  top: 269px;
  left: 56px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: -0.35px;
  line-height: 48px;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-5 {
  position: absolute;
  top: 340px;
  left: 72px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: -0.35px;
  line-height: 48px;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-6 {
  position: absolute;
  top: 410px;
  left: 77px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: -0.35px;
  line-height: 48px;
  white-space: nowrap;
}

.iphone-pro .text-wrapper-7 {
  position: absolute;
  top: 472px;
  left: 62px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: -0.35px;
  line-height: 48px;
  white-space: nowrap;
}

styleguide.css:
:root {
  --fuschia-60: rgba(252, 221, 236, 1);
  --iris-100: rgba(93, 95, 239, 1);
  --single-line-body-base-font-family: "Inter", Helvetica;
  --single-line-body-base-font-weight: 400;
  --single-line-body-base-font-size: 16px;
  --single-line-body-base-letter-spacing: 0px;
  --single-line-body-base-line-height: 100%;
  --single-line-body-base-font-style: normal;
  --size-space-200: 8px;
  --size-space-300: 12px;
  --size-radius-200: 8px;
  --color-border-brand-default: var(--color-primitives-brand-800);
  --color-primitives-brand-800: rgba(44, 44, 44, 1);
  --color-primitives-brand-100: rgba(245, 245, 245, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-border-brand-default: var(--color-primitives-brand-800);
}

[data-color-mode="SDS-dark"] {
  --color-border-brand-default: var(--color-primitives-brand-100);
}

finalpage:
index.html:

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro" ><img class="image" src="img/image-5.png" />
<div class="text-wrapper" >THANK YOU</div>
<div class="div" >FOR PARTICIPATING</div>
<p class="p" >all the best for you event!</p></div>
</body>
</html>

globals.css:
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Jaini Purva-Regular", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Jaini Purva-Regular";
  src: local("Jaini Purva-Regular");
}

style.css:
.iphone-pro {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone-pro .image {
  position: absolute;
  top: 0;
  left: 0;
  width: 402px;
  height: 874px;
  aspect-ratio: 0.66;
  object-fit: cover;
}

.iphone-pro .text-wrapper {
  position: absolute;
  top: 183px;
  left: 20px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #c26615;
  font-size: 96px;
  letter-spacing: -1.06px;
  line-height: 144px;
  white-space: nowrap;
}

.iphone-pro .div {
  position: absolute;
  top: 365px;
  left: 63px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #c26615;
  font-size: 48px;
  letter-spacing: -0.53px;
  line-height: 72px;
  white-space: nowrap;
}

.iphone-pro .p {
  position: absolute;
  top: 475px;
  left: 63px;
  font-family: "Jaini Purva-Regular", Helvetica;
  font-weight: 400;
  color: #c26615;
  font-size: 32px;
  letter-spacing: -0.35px;
  line-height: 48px;
  white-space: nowrap;
}

```


## OUTPUT:
<img width="1177" height="967" alt="Screenshot 2026-12-18 212054" src="https://github.com/user-attachments/assets/b15a63a6-2fed-4d2a-ae3f-d469083157ac" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
