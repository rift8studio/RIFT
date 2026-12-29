[Contents](../README.md) · [العربية](../Arabic/Troubleshooting.md)

# 21 · Fix common problems

Run these commands in the folder containing main.rift. If Windows cannot find rift, reopen CMD and check the installation. If several paths appear, check which version runs first.

## Command Prompt

```bat
where.exe rift
rift --version
rift doctor
rift --check main.rift
```

## Expected result

Doctor checks installed files. The last command checks the script. For syntax errors start at the first reported line and inspect the preceding line for missing quotes or braces.

## Try it

For a reproducible bug, share the version, steps, expected result and smallest safe example in [Issues](https://github.com/rift8studio/RIFT/issues). Remove private paths and keys.

---

Previous ← [Build a Windows application](Export.md) · [Contents](../README.md) · [العربية](../Arabic/Troubleshooting.md)
