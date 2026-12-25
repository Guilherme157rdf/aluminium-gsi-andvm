# aluminium-gsi-andvm

Junta as parts da release `v0.5.0-aluminium-gsi` (re-host da MysticGSI `quartz`),
converte pra raw `system.img` e publica como artifact do Actions — pronto pra
importar no AndVM.

- Build: `Aluminium-quartz-CL2B.260330.037_MysticGSI.img` (Android 17, raw ext4, ~4.72 GiB)
- SHA256 sparse: `6e112631c80b57a83312c854efac4bea603231c5ada7c4d5b24b37766dec3907`
- SHA256 raw: `cf1bda74b1728e09f2ffada842adde91b0a2c7ebca8ba83df73086e536b10d3e`

## Como baixar no celular

1. Actions → run concluída → **Artifacts** → `aluminium-quartz-andvm` (zip)
2. Extrai com ZArchiver → `system.img`
3. AndVM → Importar ROM → seleciona `system.img` → cria VM → snapshot antes do primeiro boot

Build vazada `userdebug/dev-keys`, sem garantia de boot em todo aparelho/VM.
