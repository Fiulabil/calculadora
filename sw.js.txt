const VERSAO = "calculadora-v1";
const ARQUIVOS = ["./", "./index.html", "./manifest.json", "./icone-192.png", "./icone-512.png"];

// 1. Na instalação: guarda os arquivos no celular
self.addEventListener("install", (e) => {
  e.waitUntil(caches.open(VERSAO).then((cache) => cache.addAll(ARQUIVOS)));
});

// 2. Ao ativar: apaga versões antigas guardadas
self.addEventListener("activate", (e) => {
  e.waitUntil(
    caches.keys().then((nomes) =>
      Promise.all(nomes.filter((n) => n !== VERSAO).map((n) => caches.delete(n)))
    )
  );
});

// 3. Ao abrir: usa o que está guardado; se não tiver, busca na internet
self.addEventListener("fetch", (e) => {
  e.respondWith(caches.match(e.request).then((guardado) => guardado || fetch(e.request)));
});
