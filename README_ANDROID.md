# Despertador de Remédio Falado — Projeto Android (Kotlin + Jetpack Compose)

Aplicativo Android nativo feito especialmente para pessoas idosas lembrarem de tomar seus medicamentos, com letras grandes, alto contraste, voz clara em português brasileiro (`pt-BR`), aumento gradual de volume no canal de alarme e abertura em tela cheia mesmo com o celular bloqueado ou o aplicativo fechado.

## Como gerar o arquivo APK no Android Studio (passo a passo simples)

1. **Instale o Android Studio** (versão Ladybug ou mais recente) em `https://developer.android.com/studio`.
2. **Extraia TODO o conteúdo do ZIP** para uma pasta simples sem acentos nem espaços (ex.: `C:\Projetos\DespertadorRemedio`).
   - Importante: **não** abra o projeto de dentro do ZIP sem extrair antes.
3. **Abra o Android Studio** e clique em **Open** (Abrir). Selecione a pasta **`DespertadorDeRemedioFalado`** (a que tem os arquivos `settings.gradle.kts` e `build.gradle.kts`).
4. **Aguarde o Gradle sincronizar** (na primeira vez ele baixa o Gradle 8.10.2 e as bibliotecas pela internet — aguarde até aparecer "BUILD SUCCESSFUL").
   - Se aparecer aviso pedindo **Android SDK** ou **JDK 17**, clique na opção automática para baixar/usar o **Embedded JDK (jbr-17/21)** do Android Studio.
5. **Para gerar o APK de instalação:**
   - No menu superior, clique em **Build** → **Build Bundle(s) / APK(s)** → **Build APK(s)**.
   - Quando terminar, clique em **locate** no aviso do canto inferior direito para abrir a pasta com o arquivo **`app-debug.apk`**.
6. **Como instalar e enviar para qualquer pessoa:**
   - Envie o arquivo `app-debug.apk` pelo WhatsApp, e-mail ou cabo USB.
   - No celular Android da pessoa, toque no arquivo APK.
   - Se pedir permissão para instalar de fontes desconhecidas, toque em **Configurações** → ative **Permitir desta fonte** → volte e toque em **Instalar**.
7. **Primeiros ajustes no celular (essencial em Samsung, Xiaomi e Motorola):**
   - Abra o app → toque em **Som e Nome**.
   - Cadastre o nome da pessoa (opcional).
   - Toque em **Desativar otimização de bateria** para o Android nunca atrasar o despertador.
   - Se aparecer botão para **Permitir alarmes exatos** ou **Permitir abrir na tela bloqueada**, ative ambos.
   - Toque em **Testar a voz** e **Testar o despertador agora** para conferir o som antes do primeiro horário real.

## Se aparecer algum erro no Android Studio

- **"Unsupported class file major version" ou erro de JDK:** vá em **Settings → Build, Execution, Deployment → Build Tools → Gradle** e escolha **Gradle JDK: 17 (jbr-17)**.
- **"SDK location not found":** abra **Tools → SDK Manager** e instale o **Android 15 (API 35)** e **Android SDK Build-Tools**.
- **Erro de sincronização do Gradle:** clique em **File → Sync Project with Gradle Files** com internet ativa.
- **Erro ao abrir arquivos com caminho muito longo no Windows:** extraia o ZIP direto em `C:\AppRemedio\`.
