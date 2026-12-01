# Changelog

All notable changes to `filament-cms` will be documented in this file.

## 2.0.1 - 2026-12-01

### Fixed

- Filament's `TextInput` now validates `string`: the slug generated from the name is a plain string (`Str::slug()` instead of a `Stringable`), and the verify action prefills `subject_id` as a string. Editing records / verifying requests no longer fails validation.

## 2.0.0 - 2026-08-01

**Full Changelog**: https://github.com/jeffersongoncalves/filament-cms/commits/2.0.0
