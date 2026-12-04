# dtw

[한국어](README.ko.md)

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

<!-- fork-validation: start -->
## Original vs. modified validation

Same inputs in separate R processes on a Ryzen 5 5600 with R 4.1.2. Synthetic inputs use seed 20261203. Timings are medians of three elapsed calls after one warm-up, in milliseconds. CPU worker counts are shown in the column headings. Extremely short timings are sensitive to call overhead.

Times cover the complete dtwDist matrix calculation on Linux. The parallel candidate uses eight R processes.

| Input | Original 1 | Modified 1 | Modified 8 | Result |
| --- | ---: | ---: | ---: | --- |
| Nottingham temperatures, 10 x 10 pairs of length 12 | 48.33 | 42.37 | 53.86 | Identical |
| 20 x 24 pairs of length 90 | 345.96 | 315.38 | 180.63 | Identical |
| 28 x 48 pairs of length 155 | 1,637.94 | 1,497.17 | 704.78 | Identical |

Results matched in all 3 cases. Equality checks cover return values, attributes and warning messages. Numeric comparisons allow a relative tolerance of 1e-12 when values are not identical.
<!-- fork-validation: end -->

## Expanded optimization

The common unrestricted-window path avoids temporary R matrices, and the native symmetric2 recurrence preserves the original tie order. In the default alignment of series of lengths 1,100 and 900, the first modification took 55.8 ms and the expanded path took 30.1 ms.

[Project benchmarks](https://github.com/ACORN0415/r-package-performance#expanded-validation)
