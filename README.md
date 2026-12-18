# APP EOTM

Endereço curto e app instalável (PWA) para o APP EOTM.

A página só abre o App da Web do Google Apps Script dentro de uma janela. Os dados, o login e a criptografia continuam no Google; nada de dados fica neste repositório.

- `index.html`: abre o Apps Script (constante `APP_URL`) e mostra o botão "Instalar".
- `manifest.webmanifest`, `sw.js`, `icones/`: o que faz o navegador oferecer "Instalar app".

Requer no Apps Script (Codigo.gs v8): `setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)`.
