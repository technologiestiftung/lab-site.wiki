```html
.tooltip-wrapper {
  border: 1px solid #E4E4E4;
  background: #FCFCFC;
  width: 145px; // set a fixed width
  z-index: 10;
  padding: 10px;
  font-family: 'plex-sans', sans-serif;
  font-size: 12px;
  letter-spacing: .5px;
  flex-shrink: 0;
  display: flex;
  flex-direction: column;
  overflow: auto;
  animation: .25s fadeInFromNone ease; // add a css transition to animate appearance
  opacity: 1; 
}
```