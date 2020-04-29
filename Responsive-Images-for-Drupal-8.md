First we are going to install a couple modules. As a prerequisite we need to install the "Responsive Image" module from core. We also intend to use this for css backgrounds to save as much bandwidth as possible. For that we will need to install "[Background Images Formatter](https://www.drupal.org/project/bg_image_formatter)" and "Responsive Background Images Formatter".

`drush en responsive_image bg_image_formatter responsive_bg_image_formatter`

Next lets define some breakpoints in our theme for Drupal to use.

`./themes/custom/theme_name/theme_name.breakpoints.yml`
```yaml
theme_name.screen-sm:
  label: screen-sm
  mediaQuery: '(min-width: 0px)'
  weight: 0
  multipliers:
    - 1x
theme_name.screen-md:
  label: screen-md
  mediaQuery: 'all and (min-width: 376px) and (max-width: 768px)'
  weight: 1
  multipliers:
    - 1x
theme_name.screen-lg:
  label: screen-lg
  mediaQuery: 'all and (min-width: 769px) and (max-width: 1037px)'
  weight: 2
  multipliers:
    - 1x
theme_name.screen-xl:
  label: screen-xl
  mediaQuery: 'all and (min-width: 1038px)'
  weight: 3
  multipliers:
    - 1x
```

I also like to define the breakpoints as variables in SCSS.

`./themes/custom/theme_name/src/scss/base/variables.scss`
```scss
// Smartphones
$screen-sm: 375px;

// Small tablets
$screen-md: 768px;

// Tablets and small desktops
$screen-lg: 1037px;

// Our maximum screen width
$screen-xl: 1260px;
```

Then create some media query mixins from those variables.

`./themes/custom/theme_name/src/scss/base/mixins.scss`
```scss
/**
 * https://medium.com/codeartisan/breakpoints-and-media-queries-in-scss-46e8f551e2f2
 */

// Small devices
@mixin min-sm {
  @media (min-width: #{$screen-sm}) {
    @content;
  }
}
@mixin max-sm {
  @media (max-width: #{$screen-sm}) {
    @content;
  }
}

// Medium devices
@mixin min-md {
  @media (min-width: #{$screen-md}) {
    @content;
  }
}
@mixin max-md {
  @media (max-width: #{$screen-md}) {
    @content;
  }
}

// Large devices
@mixin min-lg {
  @media (min-width: #{$screen-lg}) {
    @content;
  }
}
@mixin max-lg {
  @media (max-width: #{$screen-lg}) {
    @content;
  }
}
// Extra large devices
@mixin min-xl {
  @media (min-width: #{$screen-xl}) {
    @content;
  }
}
@mixin max-xl {
  @media (max-width: #{$screen-xl}) {
    @content;
  }
}

// Happy little css debug :)
@mixin debug {
  border: 1px dotted red;
}
```

Now we add the corresponding image styles. This one will be a catch all and we will use the "Scale" effect and only limit the width based on our breakpoints.

`http://localhost:8000/admin/config/media/image-styles/add`

![](https://raw.githubusercontent.com/cluke009/words/master/Screenshot%20from%202020-04-29%2011-01-07.png)

Here is what all the image styles look like.

`http://localhost:8000/admin/config/media/image-styles`

![](https://raw.githubusercontent.com/cluke009/words/master/Screenshot%20from%202020-04-29%2011-04-04.png)

Next we will add our theme breakpoint group to the responsive image styles and set the fallback to the largest size.

`http://localhost:8000/admin/config/media/responsive-image-style/add`

![](https://raw.githubusercontent.com/cluke009/words/master/FireShot%20Capture%20022%20-%20Add%20responsive%20image%20style%20-%20Humanetics%20-%20localhost.png)

Now we are going to apply the responsive style to our background image field formatter.

`http://localhost:8000/admin/structure/media/manage/image/display`

![](https://raw.githubusercontent.com/cluke009/words/master/Screenshot%20from%202020-04-29%2013-21-04.png)

If we inspect the source of a page that uses this field formatter we will see some additional code.

```css
<style media="(min-width: 0px)">#paragraph-stripe-1 {
  background-image: url('/sites/default/files/styles/responsive_sm/public/2020-04/humanetics_homepage_hero.jpg?itok=-TpY42Xd');
}

</style><style media="all and (min-width: 376px) and (max-width: 768px)">#paragraph-stripe-1 {
  background-image: url('/sites/default/files/styles/responsive_md/public/2020-04/humanetics_homepage_hero.jpg?itok=uhj-R_v-');
}

</style><style media="all and (min-width: 769px) and (max-width: 1037px)">#paragraph-stripe-1 {
  background-image: url('/sites/default/files/styles/responsive_lg/public/2020-04/humanetics_homepage_hero.jpg?itok=cFjs_0VX');
}

</style><style media="all and (min-width: 1038px)">#paragraph-stripe-1 {
  background-image: url('/sites/default/files/styles/responsive_xl/public/2020-04/humanetics_homepage_hero.jpg?itok=siVvvI-j');
}

</style>```