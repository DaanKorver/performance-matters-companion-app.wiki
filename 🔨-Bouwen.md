Tijdens het bouwen ben ik bezig geweest om de oude opdracht om te zetten naar SSR. Hierdoor is heel veel JavaScript onnodig en dat bespaart requests. Daarnaast heb ik natuurlijk wat performance trucjes toegepast en PWA Support.

## 🐡 Performance

### Client

Op de client heb ik een paar trucjes toegepast om de performance te verbeteren.

- Ik heb de images gecompressed doormiddel van TinyPNG en Squoosh.app.
- Ik heb gebruik gemaakt van het ```<picture>``` element om meerdere moderene file types te supporten (zoals .avif of .webp)
```html
<picture>
  <source srcset="assets/images/instructions/instruction<%= Math.floor(Math.random() * 4) + 1 %>.avif"
    type="image/avif">
  <source srcset="assets/images/instructions/instruction<%= Math.floor(Math.random() * 4)  + 1 %>.webp"
    type="image/webp">
  <img loading="lazy" width="300" height="200"
    src="assets/images/instructions/instruction<%= Math.floor(Math.random() * 4)  + 1 %>.jpg"
    alt="Foto van aftekenlijst en laptop" />
</picture>
- Alle .CSS en .JS bestanden zijn nu geminified met PostCSS.
- Alle onnodige JavaScript is verwijderd.
- Ik heb meerdere font format gebruikt (zoals woff2) om load size te verminderen.
```

### Server
- Ik heb gzip compression toegepast met de express-compression package
```js
app.use(compression())
```
- Alle info uit de API worden nu vannuit de server gerenderd om client side javascript te verminderen.

## 📱 PWA
>_Hier komt PWA dingen_