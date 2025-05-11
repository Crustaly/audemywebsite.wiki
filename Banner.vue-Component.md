# `Banner` Component (wip)

## Location
```
src/components/AccountPages/Banner.vue
```

## Overview
- The `Banner` component renders a responsive, mobile-first top banner for horizontal form layouts on mobile-medium viewports.
  - On large views, it switches to a side banner for column form layouts
  - Adapts to various screen sizes (mobile, tablet, and desktop)
- It is reusable in account-related forms (e.g., Log In, School Form, Sign Up, Forgot Password) and customizable via `props`.
  - Supports background and curve color customization & decorative images

## Table of Contents
- [Props](https://github.com/Crustaly/audemywebsite/wiki/Banner.vue-Component#props)
  - [Complete Example](https://github.com/Crustaly/audemywebsite/wiki/Banner.vue-Component#complete-example)
- [Responsive Design](https://github.com/Crustaly/audemywebsite/wiki/Banner.vue-Component#responsive-design)
- [How to Extend or Customize](https://github.com/Crustaly/audemywebsite/wiki/Banner.vue-Component#how-to-extend-or-customize)
  - [Extension Example](https://github.com/Crustaly/audemywebsite/wiki/Banner.vue-Component#extension-example) 

<hr>

## Props

| Prop          | Type    | Required / Default | Purpose                                                                                                      | Example Usage                                                       |
| ------------- | ------- | ------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| `CarlImgPath` | `String`  | Optional           | Displays a custom image (of Carl) if provided.                                                   | ```<Banner :CarlImgPath="'/assets/images/LoginImg/logo-icon.svg'" />``` |
| `bgColor`     | `String`  | Optional           | Sets the background color of the banner.<br><br> Accepts any valid CSS color value.                                  | ```<Banner bgColor="#f5bc8d" />```                                      |
| `curveColor`  | `String`  | Optional           | Sets the color for decorative SVG curves at the top of the banner.<br><br>(A matching SVG curve, using the same color, is added at the bottom for columnar form layouts.) | ```<Banner curveColor="rgba(100, 40, 55, 0.8)" />```                                   |
| `isPageShort` | `Boolean` | Optional / `false` | If `true`, adjusts layout for short pages/content (e.g., School Form).<br><br>(Reduces spacing and element sizes.) | ```<Banner :isPageShort="showSchoolForm" />```                          |

### Complete Example
```
<Banner 
    id="login-banner"
    :CarlImgPath="'/assets/images/LoginImg/logo-icon.svg'" 
    bgColor="#f5bc8d"
    curveColor="#f8cba6"
    :isPageShort="showSchoolForm"
/>
```

- `CarlImgPath` and `isPageShort` are dynamically bound using Vue's `v-bind` syntax (aka `:` shorthand), making them reactive to component state or external data.
- `bgColor` and `curveColor` accept static `String` literals (e.g., `"#f5bc8d"`) to pass custom colors.
- For the sake of consistency, the above example uses `hex` string values, but you can also use a combination of `rgb()`, `rgba()`, or standard [CSS named colors](https://developer.mozilla.org/en-US/docs/Web/CSS/named-color) like `'blue'`. 

## Responsive Design
- The `Banner` component follows mobile-first principles and uses the `checkDeviceType()` composable to adapt its layout based on screen size/device type:
  - The composable returns two flags: `isMobile` & `isTablet`
  - For reference, see: [```src/Utilities/checkDeviceType.js```](https://github.com/Crustaly/audemywebsite/blob/main/src/Utilities/checkDeviceType.js)
- `Banner` uses these to apply dynamic Vue `:class` bindings that control layout and decorative image positioning.
- Large or desktop viewports are identified when **both** `isMobile` and `isTablet` are `false`.
  - e.g., ```!isMobile && !isTablet``` 

## How to Extend or Customize
- You can modify the `Banner` component by passing custom `props` or adjusting its CSS `:class` bindings to suit your page.
  - To easily edit/add new `SVG` waves, use [GetWaves.io](https://getwaves.io/) (online tool).
- To add additional images or decorative waves to the banner, define new custom `props` in the `Banner.vue` component.
  - Then, reference these `props` in the page `<template>` by passing the image paths through Vue's dynamic binding syntax.

### Extension Example
> To add a secondary image to the banner:

**1.** Define a new `secondaryImg` prop in `Banner.vue`:
```
/* * * * * * Banner.vue * * * * * */

<script setup>

...

import { defineProps } from "vue";
const props = defineProps({
    CarlImgPath: {
        type: String,
        required: false,
    }, 
    secondaryImg: {
        type: String,
        required: false
    },
    ... 
});

... 

</script>
```

**2.** Add an `<img>` tag in the `<template>` to display the image:
```
<!-- * * * * * Banner.vue * * * * * -->

<template>
    ... 
    <img 
        :src="secondaryImg" 
        alt="Secondary Image" 
        class="absolute z-10" 
        :class="[
            !isTablet && !isMobile ? 'w-[__px] left-[__%] top-[__%]' : '',
            isTablet ? 'w-[__px] left-[__%] top-[__%]' : '',
            isMobile ? 'w-[__px] left-[__%] top-[__%]' : '',
         ]"
    />
    ...
</template>
```

**3.** Pass the image path when using the Banner component in your page:
```
<!-- * * * * * yourPageName.vue * * * * * -->

<template>
    ...
    <Banner
        :carlImgPath="'/path/to/carl/image.png'"
        :secondaryImg="'/path/to/your/image.png'"
        ...
    />
    ...
</template>
```