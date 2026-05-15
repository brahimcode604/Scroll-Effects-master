# 📜 Scroll Effects

A beautiful collection of CSS3 list scroll effects, initially created by [Hakim El Hattab](https://github.com/hakimel). 
This repository contains various scroll animations applied to lists using modern CSS 3D transforms and transitions.

## ✨ Features

- **Curl**: Pages curl up dynamically as you scroll.
- **Wave**: Items ripple like a wave in 3D space.
- **Flip**: Elements flip on their axis upon entering the viewport.
- **Fly & Reverse Fly**: Items fly into place from the background.
- **Skew & Tilt**: Asymmetric distortion effects to give a dynamic feel.
- **Helix**: Items spiral into the viewport like a DNA strand.
- **Fan**: Cards spread out in a fan-like motion.
- **Papercut**: Sleek paper-cut style animations.
- **Zipper**: Alternating items slide in from opposite sides.
- **Fade**: Smooth transparency fading.

## 🚀 Getting Started

Simply open `index.html` in any modern browser (WebKit or Firefox Nightly recommended for best CSS 3D support) to view the effects in action!

## 🛠️ Usage

The project uses `stroll.js` to dynamically bind the CSS classes to the lists based on scroll position.
Include the CSS and JS files in your project:

```html
<link rel="stylesheet" href="css/main.css">
<script src="js/stroll.js"></script>
```

And initialize the effects:

```javascript
var lists = document.querySelectorAll( '#main ul' );
for( var i = 0; i < lists.length; i++ ) {
    Stroll.bind( lists[i] );
}
```

## 📄 License
This project is open-source and free to use. Based on the original work by Hakim El Hattab.
