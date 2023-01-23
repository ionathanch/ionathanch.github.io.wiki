### Floyd–Steinberg

```
    * 7
  3 5 1    (1/16)
```

### Jarvis–Judice–Ninke

```
    * 7 5
3 5 7 5 3
1 3 5 3 1  (1/48)
```

### Stucki

```
    * 8 4
2 4 8 4 2
1 2 4 2 1  (1/42)
```

### Burkes

```
    * 8 4
2 4 8 4 2  (1/32)
```

### Sierra 3

```
    * 5 3
2 4 5 4 2
  2 3 2    (1/32)
```

### Sierra 2

```
    * 4 3
1 2 3 2 1  (1/16)
```

### Sierra Lite

```
    * 2
  1 1      (1/4)
```

### Fan

```
    * 7
1 3 5    (1/16)
```

### Shiau–Fan

```
      * 8
1 1 2 4    (1/16)
```

### Wood–Allebach

```
       *      0.2911
0.1373 0.3457 0.2258
```

### Fedoseev 3

```
       *      0.4473
0.1654 0.3872
```

### Fedoseev 4

```
       *       0.5221
0.1854 0.4689
              -0.1763
```

```
   *  4
1  4
     -1  (1/8)
```

### Fedoseev 14

```
                *       0.5423  0.0533
 0.0246  0.2191 0.4715 -0.0023 -0.1241
-0.0065 -0.0692 0.0168 -0.0952 -0.0304
```

```
           *   2^8  2^5
 2^3  2^7 2^8 -2^0 -2^6
-2^1 -2^5 2^3 -2^6 -2^4  (2^-9)
```

### References

* https://github.com/SixLabors/ImageSharp/blob/main/src/ImageSharp/Processing/Processors/Dithering/DHALF.TXT
* Floyd, Robert W. and Louis Steinberg (SID 1975). "An Adaptive Algorithm for Spatial Gray Scale", International Symposium Digest of Technical Papers, vol. 1975m, pp. 36-37.
* Jarvis, John F. and Judice, Charles N. and Ninke, William H. (1976). "A Survey of Techniques for the Display of Continuous Tone Pictures on Bi-Level Displays", Computer Graphics and Image Processing, vol. 5, pp. 13-40. https://doi.org/10.1016/S0146-664X(76)80003-2.
* Stucki, Peter (1981). "MECCA - a multiple-error correcting computation algorithm for bilevel image hardcopy reproduction", Research Report RZ1060, IBM Research Laboratory, Zurich, Switzerland. https://dominoweb.draco.res.ibm.com/1319c04d395da62c85257568004f2ab3.html.
* Shaiu, Jeng-Nan and Fan, Zhigang (1996). "Set of easily implementable coefficients in error diffusion with reduced worm artifacts", Proc. SPIE, vol. 2658, Color Imaging: Device-Independent Color, Color Hard Copy, and Graphic Arts. https://doi.org/10.1117/12.236968.
* Wong, Ping Wah and Allebach, Jan P. (Electronic Imaging 1997). "Optimum error-diffusion kernel design", Proc. SPIE, vol. 3018, Color Imaging: Device-Independent Color, Color Hard Copy, and Graphic Arts II. https://doi.org/10.1117/12.271597.
* Fedoseev, Victor (ICMV 2014). "Kernel weights optimization for error diffusion halftoning method", Proc. SPIE, vol. 9445, Seventh International Conference on Machine Vision. https://doi.org/10.1117/12.2180540.