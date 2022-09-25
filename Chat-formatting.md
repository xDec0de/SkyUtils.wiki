# Vanilla colors and text formatting

MCUtils supports all vanilla color codes and text formatting by using the char '&'.

![image](https://i.gyazo.com/5908d23acd4186a52064640eb2238689.gif)

# Hexadecimal colors

MCUtils also supports hexadecimal colors with two different formats:

**Default:** `#RRGGBB`, so that's from `#000000` up to `#FFFFFF`, the format everyone is used to.

**Simple:** Here is a simple version of the default hexadecimal pattern, which uses `#RGB`, so `#F00` translates to `#FF0000`, using half the characters at the cost of color precision, this is useful when you are limited to a few characters, for example, while renaming an item on an anvil.

![image](https://user-images.githubusercontent.com/63256529/192089236-4c526562-77b0-4efb-b78f-42d5772a72ed.png)

# Gradient colors

Gradients are also supported with two different formats:

**Default:** `<#RRGGBBText Here#RRGGBB>`, for example, `<#FF0000Hello world!#000000>` which is a gradient on the text "Hello world!" from `#FF0000` to `#000000`.

**Simple:** Same as the simple hexadecimal pattern, `<#RGBText Here#RGB>`, the example above would translate to `<#F00Hello world!#000>`

![Gradients](https://user-images.githubusercontent.com/63256529/192169538-9725f8f2-7668-4b5a-9a2e-458c48d38a15.jpg)

_Image has been modified, books aren't able to support that much colors on a single page, however, you can test it on chat._
