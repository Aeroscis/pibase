# Changelog

What changed, per version, newest first. A consumer reads this to learn what a
version brings before taking it; the git history is the long version. The
versioning rules are stated in [README.md](README.md) ("Versioning"): a `y`
release only fixes, an `x` release may add or change names, and the entry below
says which.

## 0.1.0 — first public release

The family root layer as it has been serving piplugin: the vocabulary every PI
library shares at its ABI boundary, and deliberately nothing else.

- Platform / ABI plumbing: `PI_PLATFORM_*`, `PI_EXPORT`, `PI_IMPORT`,
  `PI_LOCAL`, `PI_CALL`.
- The result-code list: `PiResult`, `PI_OK` / `PI_FAIL` / `PI_E_*`,
  `PI_SUCCEEDED` / `PI_FAILED`, `PI_APP_RESULT_BASE`.
- The 128-bit identifier: `PiGuid`, `PI_GUID()`, `pi_guid_equal()`.
- The native window handle: `PiNativeWindow`, `PI_INVALID_WINDOW`,
  `PI_IS_VALID_WINDOW`.
- The COM-style root: `IPiUnknown` / `IPiUnknownVtbl`, `PI_IID_UNKNOWN`,
  `PiRefCountedBase`, `pi_refcounted_*()`.

Header-only by design: no binary, no link step, and therefore no binary ABI
that could ever need freezing — the contract is the header, and a consumer
recompiles to adopt it. The header is valid C99 and valid C++ (both are
tested). Two packaging routes reach the same `pi::base` target:
`find_package(pibase)` on the CMake side, `pibase/0.1.0` on the Conan side.
