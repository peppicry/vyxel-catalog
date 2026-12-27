# peppicry for Vyxel Apps

A developer catalog for two Android display tools. Each listing has its own icon, screenshots and a copy of the APK signed by peppicry.

| | App | Version | Android package |
| --- | --- | --- | --- |
| <img src="repo/icons-640/dev.rodrigo.hzmonitor.24.png" width="56" alt="Hz Monitor"> | [Hz Monitor](https://github.com/peppicry/Hz-Monitor) | [1.6.0](https://github.com/peppicry/Hz-Monitor/releases/tag/v1.6.0) | `dev.rodrigo.hzmonitor` |
| <img src="repo/icons-640/app.spectra.8.png" width="56" alt="Spectra"> | [Spectra – Display Color Control](https://github.com/peppicry/Spectra) | [0.4.2 pre-release](https://github.com/peppicry/Spectra/releases/tag/v0.4.2) | `app.spectra` |

## Add to Vyxel Apps

Copy this entire address, including the fingerprint. Vyxel uses it to verify the catalog signature.

```text
https://raw.githubusercontent.com/peppicry/vyxel-catalog/main/repo?fingerprint=5FDC3C9657785AA175E2B67D535DBA8D924F5386E735DB04A40CC6B79DC9766D
```

1. In [Vyxel Apps](https://github.com/NikhilKain/vyxel-apps), open **Settings**, search for `repo` and tap **Add Your Own Repo**.
2. Tap **Add custom repo**, enter `peppicry` as the name and paste the address into **Repository URL**.
3. Save and open **peppicry**. Look for **Fingerprint verified** above the two apps.

The [catalog preview](docs/vyxel-1.2.0.png) shows both icons and the verified signature in Vyxel Apps 1.2.0. Vyxel handles its general GitHub search separately.

## Como adicionar em português

Nas configurações do Vyxel Apps, procure por `repo` e abra a opção para adicionar um repositório próprio. Use o nome `peppicry`, cole o endereço completo acima e salve. Toque em **Browse** para ver [os dois ícones e a confirmação da assinatura](docs/vyxel-1.2.0.png). A busca geral do GitHub continua usando o avatar do autor.

## Verify the files

The [signed index](repo/index-v1.jar) contains [the package list and SHA-256 hashes](repo/index-v1.json). Both APKs retain their original release signatures. The catalog uses a separate signing certificate.

| Certificate | SHA-256 |
| --- | --- |
| Catalog | `5FDC3C9657785AA175E2B67D535DBA8D924F5386E735DB04A40CC6B79DC9766D` |
| APKs | `36A12DB0F9B51603968CFDF76C238F08C2A0F32837CB5D9D829EA079718C50E1` |

This catalog is maintained separately from the upstream releases. The links above point to the original projects and release notes.
