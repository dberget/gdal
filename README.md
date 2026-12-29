GDAL - Geospatial Data Abstraction Library
====

> **This is a fork of [OSGeo/gdal](https://github.com/OSGeo/gdal) with faster `average` and `mode` resampling in the warper.** It is not the official version: for that, and for its documentation and support, go there.
>
> This tag is GDAL 3.12.2 with the change; `master` has it on GDAL's development version. One file differs, `alg/gdalwarpkernel.cpp`. Measured against OSGeo/gdal `89cbb9b` on x86-64 Linux (Ryzen 7 5700X, gcc, Release), user time of the whole `gdalwarp`, least of 5 runs (`mode` on 16-bit integers: one run):
>
> | `gdalwarp` | before | after | |
> |---|---|---|---|
> | `-r average`, UInt16, 10 to 30 m | 0.52 s | 0.25 s | 2.1x faster |
> | `-r average`, UInt16, 10 to 250 m | 0.23 s | 0.08 s | 3.1x faster |
> | `-r average`, Float32, 30 to 90 m | 0.18 s | 0.09 s | 1.9x faster |
> | `-r mode`, Byte classes, 20 to 60 m | 0.67 s | 0.32 s | 2.1x faster |
> | `-r mode`, UInt16, 10 to 30 m | 0.59 s | 0.09 s | 6.5x faster |
> | `-r mode`, Int16, 10 to 30 m | 8.71 s | 0.90 s | 9.7x faster |
>
> What changed: `average` takes a weighted sum and divides once for each target pixel, not once for each source pixel; `mode` clears only the entries of its table that it used, and is done at once with a box that holds a single value.
>
> It applies to 8 and 16-bit integers, and for `average` to Float32. Other types, densities and boxes over the antimeridian go the original way, and so do the other resampling methods.
>
> The pixels were the same in nearly all of the cases compared. The exceptions are exact ties in `average`, where the last digit can differ: 24 of 9.4 million pixels in one UInt16 case (by 1), 2,479 of 3.2 million in one Float32 case and 3 of 1 million in another (by 0.00003).
>
> GDAL's own test suite (`autotest`) has not been run on this change, and neither it nor the times were checked on arm64.

[![Build Status](https://github.com/OSGeo/gdal/actions/workflows/linux_build.yml/badge.svg)](https://github.com/osgeo/gdal/actions?query=workflow%3A%22Linux+Builds%22+branch%3Amaster)
[![Build Status](https://github.com/OSGeo/gdal/actions/workflows/macos.yml/badge.svg)](https://github.com/osgeo/gdal/actions?query=workflow%3A%22MacOS+build%22+branch%3Amaster)
[![Build Status](https://github.com/OSGeo/gdal/actions/workflows/windows_build.yml/badge.svg)](https://github.com/osgeo/gdal/actions?query=workflow%3A%22Windows+builds%22+branch%3Amaster)
[![Build Status](https://github.com/OSGeo/gdal/actions/workflows/android_cmake.yml/badge.svg)](https://github.com/osgeo/gdal/actions?query=workflow%3A%22Android+CMake+build%22+branch%3Amaster)
[![Build Status](https://github.com/OSGeo/gdal/actions/workflows/clang_static_analyzer.yml/badge.svg)](https://github.com/osgeo/gdal/actions?query=workflow%3A%22CLang+Static+Analyzer%22+branch%3Amaster)
[![Build Status](https://github.com/OSGeo/gdal/actions/workflows/code_checks.yml/badge.svg)](https://github.com/osgeo/gdal/actions?query=workflow%3A%22Code+Checks%22+branch%3Amaster)
[![Build Status](https://github.com/OSGeo/gdal/actions/workflows/conda.yml/badge.svg)](https://github.com/osgeo/gdal/actions?query=workflow%3A%22Conda%22+branch%3Amaster)
[![Build Status](https://scan.coverity.com/projects/749/badge.svg?flat=1)](https://scan.coverity.com/projects/gdal)
[![Documentation build Status](https://github.com/OSGeo/gdal/workflows/Docs/badge.svg)](https://github.com/osgeo/gdal/actions?query=workflow%3A%22Docs%22+branch%3Amaster)
[![Fuzzing Status](https://oss-fuzz-build-logs.storage.googleapis.com/badges/gdal.svg)](https://issues.oss-fuzz.com/issues?q=status:open%20gdal)
[![Coverage Status](https://coveralls.io/repos/github/OSGeo/gdal/badge.svg?branch=master)](https://coveralls.io/github/OSGeo/gdal?branch=master)
[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/8250/badge)](https://www.bestpractices.dev/projects/8250)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/OSGeo/gdal/badge)](https://securityscorecards.dev/viewer/?uri=github.com/OSGeo/gdal)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5884351.svg)](https://doi.org/10.5281/zenodo.5884351)

[![Powered by NumFOCUS](https://img.shields.io/badge/powered%20by-NumFOCUS-orange.svg?style=flat&colorA=E1523D&colorB=007D8A )](http://numfocus.org)


GDAL is an open source MIT licensed translator library for raster and vector geospatial data formats.

* Main site: https://gdal.org - Developer and user docs, links to other resources
* GIT repository: https://github.com/OSGeo/gdal
* Bug tracker: https://github.com/OSGeo/gdal/issues
* Download: https://download.osgeo.org/gdal
* Mailing list: https://lists.osgeo.org/mailman/listinfo/gdal-dev

[//]: # (numfocus-fiscal-sponsor-attribution)

The GDAL project uses a [custom governance](./GOVERNANCE.md)
and is fiscally sponsored by [NumFOCUS](https://numfocus.org/). Consider making
a [tax-deductible donation](https://numfocus.org/donate-to-gdal) to help the project
pay for developer time, professional services, travel, workshops, and a variety of other needs.

<div align="center">
  <a href="https://numfocus.org/project/gdal">
    <img height="60px"
         src="https://raw.githubusercontent.com/numfocus/templates/master/images/numfocus-logo.png"
         align="center">
  </a>
</div>
<br>

NumFOCUS is 501(c)(3) non-profit charity in the United States; as such, donations to
NumFOCUS are tax-deductible as allowed by law. As with any donation, you should
consult with your personal tax adviser or the IRS about your particular tax situation.

### How to build

See [BUILDING.md](BUILDING.md)

### How to contribute

See [CONTRIBUTING.md](CONTRIBUTING.md)

### Docker images

See [docker/](docker/)

### Code of Conduct

See [doc/source/community/code_of_conduct.rst](doc/source/community/code_of_conduct.rst)

### Security policy

See [SECURITY.md](SECURITY.md)

### Citing GDAL/OGR in publications

See [CITATION](CITATION) and [CITATION.cff](CITATION.cff)

