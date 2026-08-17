# ITME EnergiKompas Release Checklist

Use this checklist before publishing a new ITME EnergiKompas GitHub release.

---

## 1. Version

- [ ] ITME EnergiKompas version updated in the package
- [ ] `sensor.itme_energikompas_version` reports the intended release version
- [ ] Dashboard version reviewed
- [ ] `dashboard/MANIFEST.md` updated
- [ ] Changelog updated
- [ ] Release notes prepared
- [ ] Git tag matches the ITME EnergiKompas version

---

## 2. Runtime package

- [ ] `/config/packages/itme_energikompas/` is the tested runtime source
- [ ] Repository package exists under `packages/itme_energikompas/`
- [ ] Runtime and repository package file lists are identical
- [ ] Runtime and repository package contents are identical

Validation:

```bash
diff -qr \
  /config/packages/itme_energikompas \
  /config/itme_energikompas/packages/itme_energikompas