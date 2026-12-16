# ITAIM BANK

## Como gerar o APK (pelo GitHub)

1. Crie um repositório no GitHub e envie **todos** os arquivos desta pasta (incluindo a pasta oculta `.github`).
2. Vá na aba **Actions** do repositório. O workflow "Gerar APK" roda sozinho a cada envio (ou clique em **Run workflow**).
3. Quando terminar (uns 5 a 10 min), abra a execução e baixe **ITAIM-BANK-apk** em *Artifacts*.
4. Descompacte e instale o `app-debug.apk` no celular (permita "instalar apps de fontes desconhecidas").

## Estrutura
- `www/index.html` – o app
- `android-res/` – ícones da logo
- `assets/` – logo em alta (ícone e splash)
- `capacitor.config.json` / `package.json` – configuração do Capacitor
