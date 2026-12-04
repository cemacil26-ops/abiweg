# Abi-Weg online stellen (vom Handy aus, mit GitHub Pages)

1. Im Handy-Browser auf github.com ein kostenloses Konto anlegen.
2. Oben rechts auf das Plus tippen, dann "New repository". Name zum Beispiel abiweg, Sichtbarkeit Public, dann "Create repository".
3. Auf "uploading an existing file" tippen und alle Dateien dieses Ordners hochladen (index.html, manifest.webmanifest, sw.js und die vier PNG-Bilder). Dann "Commit changes".
4. Im Repository auf "Settings", dann "Pages". Bei "Source" "Deploy from a branch" wählen, Branch "main" und Ordner "/ (root)", speichern.
5. Nach ein bis zwei Minuten steht dort deine Adresse, zum Beispiel https://DEINNAME.github.io/abiweg/ . Das ist der Link für deine Tester.

Auf dem Handy: Link öffnen, dann im Browser-Menü "Zum Home-Bildschirm hinzufügen" (iPhone: Teilen-Symbol, Android: Menü mit drei Punkten).

Updates: Neue index.html im Repository hochladen und bestätigen. Die Tester bekommen die neue Version beim nächsten Öffnen mit Netz.

Hinweis: Auf GitHub ist Public Pflicht für kostenloses Pages. Das heißt, jeder kann den Quelltext der App sehen. Für den Test ist das in Ordnung. Wer das nicht will, nimmt Cloudflare Pages oder Netlify.
