[Contents](../README.md) · [العربية](../Arabic/Export.md)

# 20 · Build a Windows application

Open a new Command Prompt in a writable folder. Run each line separately. Choose a fresh project name. Close the app after the run command. Studio also offers Export → Build single EXE.

## Command Prompt

```bat
rift --version
rift doctor
rift new MyApp
rift --check MyApp
rift run MyApp
rift build MyApp
MyApp\dist\MyApp.exe --verify
```

## Expected result

Look in MyApp’s dist folder. If the file name differs, use the actual name. Verification checks bundled scripts without opening the interface.

## Try it

Test the EXE on a second Windows machine. Review assets and fonts before sharing. Keep secrets outside the project.

---

Previous ← [RIFT Studio and debugging](Studio.md) · Next → [Fix common problems](Troubleshooting.md)
