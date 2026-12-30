# DSmixsom

PWA do simulador de mesa de som automotivo CLOF22.

## Publicar no GitHub Pages
1. Envie **todo o conteúdo desta pasta** para a raiz do repositório `artuhrbraz-cmd/DSmixsom`.
2. No GitHub, abra **Settings → Pages**.
3. Em **Build and deployment**, escolha **Deploy from a branch**.
4. Selecione `main` e `/ (root)` e salve.
5. Aguarde o GitHub Pages publicar. O endereço esperado é `https://artuhrbraz-cmd.github.io/DSmixsom/`.

## Instalação
- iPhone: abrir o endereço no Safari → Compartilhar → Adicionar à Tela de Início.
- Android: abrir no Chrome → Instalar aplicativo / Adicionar à tela inicial.

## Áudio em segundo plano
O app declara metadados e ações de mídia via Media Session para controles de reprodução compatíveis. O iOS pode suspender páginas/PWAs e contextos Web Audio em segundo plano; por isso, a reprodução contínua com DSP não pode ser garantida em todos os modelos/versões. É necessário validar em um iPhone real. Para garantia de áudio em background com DSP, a evolução correta é um wrapper iOS nativo com capability de áudio em background.

As músicas são selecionadas localmente e não são armazenadas no cache do PWA.
