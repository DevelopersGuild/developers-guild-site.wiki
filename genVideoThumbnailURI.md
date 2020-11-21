# genVideoThumbnailURI
This function given the input of a YTID a video id that can be returned from 
[genVideoID](https://github.com/DevelopersGuild/developers-guild-site/wiki/genVideoID)
Will pull a URI for a high quality video thumbnail.

Example
```jsx
   <NetworkBackgroundImage className={css(stylesheet.randomStyle)} 
    source={genVideoThumbnailURI(props.source)} >.....
```