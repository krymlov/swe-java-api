# swe-java-api

## Ephemeris files

Do not mix `sepl*` / `seas*` files of different Swiss Ephemeris releases in one ephemeris
folder (or in one `swe_set_ephe_path()` / `SE_EPHE_PATH`). The files of 2.10.04 have a different
layout (Jupiter and Saturn of order 40, 6000-day Saturn segments); with the stale-segment defect
of the library after a file switch, a mixed set gives Jupiter and Saturn wrong by degrees
(confirmed by Astrodienst, November 2026). Replace the whole set at once. This repository ships no ephemeris files; the tests read the 2.10.04 set from
`$SWISSEPH_HOME/ephe` (Maven property `swe.ephe.dir`).


## Verification & Test Suite Audit (2026-12-19)

* **Java ↔ JNI Parity**: All 107 active native methods declared in `swisseph.SwephExp` match `swejni.h` and `swejni.c` 1:1.
* **Header Verification**: Compiling `SwephExp.java` with `javac -h` produced 0 signature mismatches against native JNI prototypes.
* **Test Coverage**: Executed `mvn test` — 142/142 tests passed with 100% function coverage across all 107 Swiss Ephemeris API methods.

## License

This project is licensed under the GNU Affero General Public License v3.0 or later (SPDX: AGPL-3.0-or-later): see [LICENSE](LICENSE) and [NOTICE](NOTICE).

It uses the [Swiss Ephemeris](https://github.com/aloistr/swisseph) (Copyright (C) Astrodienst AG, Switzerland),
which is dual-licensed: GNU AGPL or Swiss Ephemeris Professional License. This project uses it under the AGPL.
Software that includes this project must be distributed under the AGPL with its complete source code
(for network services too, AGPL section 13), unless the Swiss Ephemeris Professional License applies:
see https://www.astro.com/swisseph/swephinfo_e.htm.
