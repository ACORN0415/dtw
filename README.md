# dtw

## Performance work in this fork

Based on the CRAN Git mirror of dtw 1.23-3. Set `options(dtw.dist.cores = 8L)` on a Unix-like system to use independent processes for the default numeric matrix calculation. The default is one process. Existing custom arguments use the serial path.

**Benchmark.** 1,536 ordered pairs of length 160. Warm elapsed time was measured three times on a
Ryzen 5 5600 host. Median time went from 1.717 s to 0.499 s
with 8 worker(s) in the measured configuration.

```sh
git clone --branch dtwdist-parallel https://github.com/ACORN0415/dtw.git
cd dtw
R CMD INSTALL .
```
