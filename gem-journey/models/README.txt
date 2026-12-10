REAL 3D SCANS FOR GEM JOURNEY
=============================
The app has hand-built 3D models of the main attractions. You can replace any of them with a
real photogrammetry scan (.glb). The app scales it to the right height and puts it in place.

1. Get a .glb scan (e.g. from Sketchfab; check the licence allows reuse and credit the author).
2. Save it in this folder with one of these exact names:
     ramesses.glb          Colossus of Ramesses II (Grand Hall)
     ramesses-tanis.glb    Ramesses II of Tanis (Glass Hall)
     ptolemaic-king.glb    Ptolemaic king
     ptolemaic-queen.glb   Ptolemaic queen
     merenptah-column.glb  Victory column of Merenptah
     senusret.glb          Seated Senusret I (used for all 10 on the Grand Staircase)
     stair-king.glb        Standing kings on the Grand Staircase
     obelisk.glb           Hanging Obelisk
     mask.glb              Golden mask of Tutankhamun
     boat.glb              Khufu's solar boat
3. List the names you added in manifest.json, e.g.:   ["ramesses", "mask"]
4. Serve the folder over http (e.g. run:  python -m http.server 8000  in gem-journey)
   and open http://localhost:8000 . Scans don't load when index.html is opened by double-click.

Tip: keep each scan under ~5 MB for phones (decimate in Blender or use gltf-transform).
