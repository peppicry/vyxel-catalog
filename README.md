# peppicry for Vyxel Apps and F-Droid

A developer catalog for two Android display tools. Each listing has its own icon, screenshots and a copy of the APK signed by peppicry.

| | App | Version | Android package |
| --- | --- | --- | --- |
| <img src="repo/icons-640/dev.rodrigo.hzmonitor.24.png" width="56" alt="Hz Monitor"> | [Hz Monitor](https://github.com/peppicry/Hz-Monitor) | [1.6.0](https://github.com/peppicry/Hz-Monitor/releases/tag/v1.6.0) | `dev.rodrigo.hzmonitor` |
| <img src="repo/icons-640/app.spectra.8.png" width="56" alt="Spectra"> | [Spectra – Display Color Control](https://github.com/peppicry/Spectra) | [0.4.2 pre-release](https://github.com/peppicry/Spectra/releases/tag/v0.4.2) | `app.spectra` |

[Vyxel Apps](#add-to-vyxel-apps) · [F-Droid](#add-to-f-droid)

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

## Add to F-Droid

This independent repository is maintained by peppicry. In F-Droid, open **Repositories → +**. Scan the [QR code](fdroid/peppicry.png) or paste the entire address below. Check the [two apps and their icons](docs/fdroid-2.0.3.png) and tap **Add repository**.

<img src="fdroid/peppicry.png" width="260" alt="QR code for the peppicry F-Droid repository with its signing fingerprint">

```text
https://raw.githubusercontent.com/peppicry/vyxel-catalog/main/fdroid/repo?fingerprint=5FDC3C9657785AA175E2B67D535DBA8D924F5386E735DB04A40CC6B79DC9766D
```

**Hz Monitor** has an **Install** button on its page. For the **Spectra** pre-release, scroll down to **Versions → 0.4.2 → Install**.

The [F-Droid index](fdroid/repo/index-v2.json) serves the original signed releases. Spectra 0.4.2 is a pre-release that checks GitHub and downloads updates over Wi-Fi by default. To turn this off, open **Settings → App updates** in Spectra.

### Como instalar pelo F-Droid

1. Abra **Repositórios → +** no F-Droid. Leia o [QR Code](fdroid/peppicry.png) em outra tela ou cole o endereço completo acima, incluindo a impressão digital.
2. Confira o nome **peppicry** e [os dois ícones](docs/fdroid-2.0.3.png). Toque em **Adicionar repositório**. Essa é uma fonte independente mantida pelo desenvolvedor.
3. Na página do **Hz Monitor**, toque em **Instalar**. No **Spectra**, role até [**Versões → 0.4.2 → Instalar**](docs/fdroid-spectra.png). O Spectra está em pré-lançamento.

Os APKs têm a mesma assinatura das versões no GitHub. O Spectra 0.4.2 consulta o GitHub e baixa atualizações por Wi-Fi por padrão. Para desativar o recurso, abra **Configurações → Atualizações do Spectra** no aplicativo.

## Verify the files

The [signed index](repo/index-v1.jar) contains [the package list and SHA-256 hashes](repo/index-v1.json). Both APKs retain their original release signatures. The catalog uses a separate signing certificate.

| Certificate | SHA-256 |
| --- | --- |
| Catalog | `5FDC3C9657785AA175E2B67D535DBA8D924F5386E735DB04A40CC6B79DC9766D` |
| APKs | `36A12DB0F9B51603968CFDF76C238F08C2A0F32837CB5D9D829EA079718C50E1` |

This catalog is maintained separately from the upstream releases. The links above point to the original projects and release notes.
