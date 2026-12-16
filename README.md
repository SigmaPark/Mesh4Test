# Mesh4Test

Test meshes for 3D geometry experiments. Mesh files are not stored in the git history;
they are attached to GitHub Releases.

## Files

| File | Release | Size | SHA-256 |
|---|---|---|---|
| `teeth_bin.ply` | `v1` | 38,000,243 B | `4c85912f468e641107c622ab2738caceae2614b823bc3db6ca6f59a4b5a0fd6a` |

### teeth_bin.ply

Plaster cast of teeth, scanned with an Artec 3D scanner.
Binary little-endian PLY, 999,998 vertices, 2,000,000 triangular faces.
Renamed from the original `Plaster_cast_of_teeth_BIN.ply`; contents unchanged.

```
curl -LO https://github.com/SigmaPark/Mesh4Test/releases/download/v1/teeth_bin.ply
echo "4c85912f468e641107c622ab2738caceae2614b823bc3db6ca6f59a4b5a0fd6a  teeth_bin.ply" | sha256sum -c
```

## License

`teeth_bin.ply` — "Plaster cast of teeth" by Artec Group inc. (www.artec3d.com),
licensed under [CC BY 3.0](http://creativecommons.org/licenses/by/3.0/).
The full license text is in `license.txt`.
