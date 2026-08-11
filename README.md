<p align="center"><img src="logo.png" width="128" alt="MVSOUL-MAC"></p>

# SOUL-MV para Mac (Apple Silicon)

Instalador **único** do SOUL-MV / MVPEP da MV rodando **nativo** no macOS Apple Silicon
(M1–M5): Chromium 87 + Adobe Flash (PPAPI) + LAS em Java — **sem VM, sem Wine, sem CrossOver**.

> Redistribuição **autorizada pela MV**. O código-fonte é mantido em repositório privado.

## Download

➡️ Baixe **`SOUL-MV-Completo-Mac.dmg`** na aba **[Releases](../../releases/latest)**.

Confira a integridade (SHA-256) — veja `SHA256SUMS.txt`:
```
shasum -a 256 SOUL-MV-Completo-Mac.dmg
# deve bater com:
207c4d8b7da76bc100274a383997b47a415c92328dc3d7e75e8b86a9109f52d4
```

## Instalação

1. Abra o **DMG** e rode **`SOUL-MV-Installer.pkg`**.
   O pacote é *adhoc* (não notarizado), então na 1ª vez:
   **clique-direito no .pkg → Abrir → Abrir**. Informe a senha de admin.
2. **Aprove o perfil** "SOUL-MV - Política Flash" que abre ao instalar:
   Ajustes do Sistema → Geral → VPN e Gerenciamento de Dispositivos → o perfil → **Instalar**. (1× por Mac.)
3. Abra o app **MVSOUL-MAC** (em Aplicativos / Launchpad) e faça login.

## Uso

- **1× por sessão**, ao abrir a 1ª tela em Flash: clique no aviso do Flash → **Permitir**.
  Esse gesto é intrínseco do Chromium 87 e **não pode ser eliminado** (mesmo com política forçada).
  Depois dele, tudo funciona normal.
- Trocar a URL do ambiente: edite `~/.config/soulmv/url.txt`.

## Requisitos

- macOS Apple Silicon (M1–M5).
- Internet **1×** na 1ª execução, apenas se o **Rosetta 2** ainda não estiver instalado
  (é instalado automaticamente). Fora isso, funciona offline.

## Resiliência

Um serviço de auto-reparo restaura Chromium/Flash/apps e o Rosetta caso um update do macOS
os remova — o sistema não "para de funcionar" após atualizações.
