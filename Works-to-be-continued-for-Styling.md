Genius Themes
- Native Theme - obsolete
- Native Theme + React (`desktop_react`) - Majority
- Native Theme + React + Primis (`desktop_react_atf`) - cookie based

The styling used in this Userscript
- Genius React (`geniusReact`)
- Genius React with Primis (`geniusReactPrimis?`) 
- Clean White (`cleanwhite`)
- Spotify (`spotify`)


To make them easier to use & read & adapt further changes, we must do some coding reviews!!

1. Dig out the common coding among themes and make colors and styles with pure CSS only. **`display:none` instead of DOM removal**
2. Try to normalize the CSS rules to adopt both `desktop_react` and `desktop_react_atf`. (ClassNamesssss)
3. Try to normalize the CSS coloring so that common CSSs can be used and just change few CSS for various styles. **[Using_CSS_custom_properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)**
4. Consider Genius React shall be the base design and on top of it to develop `cleanwhite` and `spotify`; **This must be done by CSS rules.**



Related Issues: 
* [Genius Lyrics #18 - Styles & Coding ](https://github.com/cvzi/genius-lyrics-userscript/issues/18)
* [Genius Lyrics #15 - AutoScrolling ](https://github.com/cvzi/genius-lyrics-userscript/issues/15)
* [Genius Lyrics #37 - WithPrimis ](https://github.com/cvzi/genius-lyrics-userscript/pull/37)

Note:
- Do not use `:has(...)` !!
- `content-visibility` alone is not preferred.

