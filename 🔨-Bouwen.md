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
```
- Alle .CSS en .JS bestanden zijn nu geminified met PostCSS.
- Alle onnodige JavaScript is verwijderd.
- Ik heb meerdere font format gebruikt (zoals woff2) om load size te verminderen.

### Server
- Ik heb gzip compression toegepast met de express-compression package
```js
app.use(compression())
```
- Alle info uit de API worden nu vannuit de server gerenderd om client side javascript te verminderen.

### Minify Script
```js
const inputCss = path.join(__dirname, '/public/styles/style.css')
const outputCss = path.join(__dirname, '/public/styles/style.min.css')

const jsFiles = ['modules/drag.js', 'modules/navigation.js', 'main.js']

fs.readFile(inputCss, (err, buffer) => {
  postcss([autoprefixer, cssnano])
    .process(buffer, { from: inputCss, to: outputCss })
    .then(result => {
      fs.writeFile(outputCss, result.css, () => true)
    })
})

jsFiles.forEach(file => {
  const inputPath = path.join(__dirname, `/public/scripts/${file}`)
  let outputName = file.split('.')
  outputName[1] = 'min'
  outputName[2] = 'js'
  outputName = outputName.join('.')
  const outputPath = path.join(__dirname, `/public/scripts/${outputName}`)
  //Minify JS here
  fs.readFile(inputPath, (err, buff) => {
    const code = buff.toString()
    const result = uglifyJS.minify(code)
    fs.writeFile(outputPath, result.code, () => true)
  })
})

```

## 📱 PWA
Om de MijnHvA te kunnen installeren als app moest ik de companion omzetten naar een PWA. Hiervoor heb de manifest.json en de service worker gebruikt.

Een belangrijk deel van het maken van de PWA was de offline support. Hiervoor heb ik gebruik gemaakt van static en dynamic caching.

**Static Caching**
```js
self.addEventListener('install', event => {
  // console.log('Service Worker has been installed')
  event.waitUntil(
    caches.open(STATIC_CACHE_NAME).then(cache => {
      console.log('caching shell assets')
      cache.addAll(STATIC_ASSETS)
    })
  )
})
```

**Dyanmic Caching**
```js
self.addEventListener('fetch', event => {
  // console.log('fetch event', event)
  event.respondWith(
    caches
    .match(event.request)
    .then(cacheRes => {
      return (
        cacheRes ||
        fetch(event.request).then(fetchRes => {
          return caches.open(DYNAMIC_CACHE_NAME).then(cache => {
            cache.put(event.request.url, fetchRes.clone())
            return fetchRes
          })
        })
      )
    })
    .catch(() => caches.match('/offline'))
  )
})
```