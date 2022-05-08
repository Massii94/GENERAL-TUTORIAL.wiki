remove those images without their matching txt files:
```
cd images
for f in *.jpg; do [ -f "./${f%.*}.txt" ] || echo rm "$f"; done
```