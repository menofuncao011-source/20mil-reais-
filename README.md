# Desafio dos 20 Mil — projeto Android

Aplicativo Android simples que abre a tabela de economia localmente em uma WebView.
O HTML, CSS e JavaScript ficam dentro do APK; não precisa de internet para usar.

## Como gerar o APK no Android Studio

1. Instale o Android Studio em um computador.
2. Extraia este ZIP.
3. No Android Studio, escolha **Open** e selecione a pasta `Desafio20MilAndroid`.
4. Aguarde o Gradle Sync. Use JDK 17 se o Android Studio solicitar.
5. Selecione **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. O APK de debug será criado em `app/build/outputs/apk/debug/app-debug.apk`.

Para instalar no celular, transfira esse APK e abra-o no Android. Talvez seja necessário permitir a instalação de apps dessa fonte.

## Observações

- Nome: Desafio dos 20 Mil
- Pacote: `com.desafio.vintemil`
- Min Android: 6.0 (API 23)
- A tabela tem 220 valores que somam exatamente R$ 20.000,00.
- O progresso é salvo no armazenamento local do app. Ao desinstalar o aplicativo ou limpar os dados, o progresso pode ser apagado.
