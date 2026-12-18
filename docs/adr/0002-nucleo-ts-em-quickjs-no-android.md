# Núcleo TypeScript compartilhado, rodando em QuickJS no Android

A regra do domínio (idiomas, `prompt` do Whisper, Formas ouvidas, Limpeza, troca de modelo, Termo aprendido, Dicionário e configurações) fica em `packages/core`, em TypeScript puro e sem APIs de plataforma: HTTP, armazenamento e relógio entram como portas injetadas, e o áudio entra como referência a arquivo. No Android, o app é Kotlin com telas em Compose, e roda esse núcleo dentro do serviço por QuickJS (`quickjs-kt`), a partir de um bundle esbuild copiado para `assets`. Escolhemos assim porque o TypeScript precisa rodar sem Activity, e porque a outra saída, escrever a lógica duas vezes, faz as versões divergirem, como aconteceu no TypeLate.

## Considered Options

- **React Native (Headless JS):** roda sem tela, mas soma uma terceira toolchain, APK muito maior e upgrades frequentes.
- **Capacitor:** a ponte exige Activity, então não serve ao Ditado, que roda em serviço.
- **Jetpack JavaScriptEngine:** menor, mas os recursos variam com a versão do WebView de cada aparelho.
- **Escrever duas vezes:** sem runtime extra, porém toda mudança é feita duas vezes.

## Consequences

- A fronteira Kotlin↔JS é serializada. O áudio nunca a atravessa: passa só a referência ao arquivo.
- Os casos de teste do núcleo ficam em JSON no pacote. O Vitest e o JUnit (contra o bundle) rodam os mesmos casos.
- Se o `quickjs-kt` for abandonado, troca-se o binding sem mexer no núcleo.
