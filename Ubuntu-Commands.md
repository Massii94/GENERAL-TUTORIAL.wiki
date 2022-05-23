remove those images without their matching txt files:
```
cd images
for f in *.png; do [ -f "./${f%.*}.txt" ] || rm "$f"; done
```