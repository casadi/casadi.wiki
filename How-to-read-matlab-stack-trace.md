```
0x00007f4c2f0059f5 /home/jgillis/meco-group/cpp_splines/buildmatlab/swig/../src/libsplines.so+01149429 _ZNK6spline8Function9fast_evalERK9AnyTensor+00002691
```

Convert to hex: `01149429` -> 0x1189F5
```
addr2line -p -C -f -e src/libsplines.so 0x1189F5
```
```
spline::Function::fast_eval(AnyTensor const&) const at /home/jgillis/meco-group/cpp_splines/src/Function/Function.cpp:307 (discriminator 4)
```

The crashing instance and library must be the same (also both `Debug` mode or `RelWithDebInfo` mode!)