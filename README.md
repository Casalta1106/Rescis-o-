# Minha Rescisão

App Android (WebView offline) com os detalhes da rescisão e um plano de para onde vai o dinheiro.

## Como baixar o APK
1. Abra a aba **Releases** deste repositório e baixe `Minha-Rescisao.apk`.
2. No celular, permita instalar apps de fontes desconhecidas e abra o arquivo.

O APK é gerado automaticamente pelo GitHub Actions a cada push na branch `main`.

## Estrutura
- `app/src/main/assets/index.html`: toda a interface (valores e plano)
- `app/src/main/java/br/com/rescisao/MainActivity.java`: WebView

Os valores são estimativas. Confira no termo de rescisão (TRCT) e no extrato do FGTS.
