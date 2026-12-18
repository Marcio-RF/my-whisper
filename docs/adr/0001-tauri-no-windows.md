# Tauri v2 no Windows, não Electron

O app do Windows usa Tauri v2 (Rust + WebView2), com a interface em React + Vite. Nos dois frameworks, o atalho Ctrl+Win (hook `WH_KEYBOARD_LL`) e a inserção por `SendInput` exigem código nativo. No Tauri, esse código fica em Rust dentro do próprio app, e o instalador tem cerca de 10 MiB, contra mais de 150 MiB do Electron. Gravação de áudio (`cpal`), inserção, leitura do campo por UI Automation, janela do FAB sem foco e HTTP ficam em Rust. O núcleo TS roda na webview principal, escondida enquanto o app está na bandeja.

## Consequences

- Depende do WebView2, presente no Windows 11 e na maioria dos Windows 10; o instalador NSIS inclui o bootstrapper. Suporte: Windows 10 22H2+ e 11, x64.
- O áudio é gravado em Rust, e não por `getUserMedia`, porque o Ditado começa pelo atalho sem janela visível e o `getUserMedia` numa janela sem foco do WebView2 não foi verificado.
