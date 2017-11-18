```
0x00007f4c2f0059f5 /home/jgillis/meco-group/cpp_splines/buildmatlab/swig/../src/libsplines.so+01149429 _ZNK6spline8Function9fast_evalERK9AnyTensor+00002691
```

Convert to hex: `01149429` -> 0x1189F5
```
addr2line -e src/libsplines.so 0x1189F5
```

The crashing instance and library must be the same (also both debug mode!)