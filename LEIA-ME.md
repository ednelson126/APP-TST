# Inspeção de Segurança · Minalba Brasil (Filial Belém)

Aplicativo web instalável (PWA). Funciona em celular, tablet e computador, sem conta no claude.ai, e abre mesmo sem internet depois da primeira visita.

Arquivos: `index.html` (o aplicativo), `manifest.webmanifest`, `sw.js` (modo offline) e os ícones `.png`. Mantenha todos na mesma pasta.

## Publicar no GitHub Pages (gratuito)

1. Entre em github.com e clique em **New repository**. Nome sugerido: `inspecao-minalba`. Marque **Public** (o Pages gratuito exige repositório público) e crie.
2. Em **Add file > Upload files**, envie todos os arquivos desta pasta e confirme em **Commit changes**.
3. Vá em **Settings > Pages**. Em **Source**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)`, e salve.
4. Em 1 a 2 minutos o endereço aparece nessa mesma tela, no formato `https://SEU-USUARIO.github.io/inspecao-minalba/`.

Atenção: o código do aplicativo ficará público, mas ele não contém dados de inspeção. As inspeções ficam só no aparelho de quem as preenche.

Alternativa sem GitHub: arraste a pasta em app.netlify.com/drop e o endereço sai na hora.

## Instalar no celular

- **Android (Chrome):** abra o endereço, menu ⋮ > **Instalar app** (ou **Adicionar à tela inicial**).
- **iPhone (Safari):** abra o endereço, botão de compartilhar > **Adicionar à Tela de Início**.

## Atualizar depois

No repositório, use **Add file > Upload files** e envie os arquivos novos com o mesmo nome (o GitHub substitui). Na versão 2.0 mudaram `index.html` e `sw.js`. Quem abrir o aplicativo com internet recebe a nova versão. Se mudar outros arquivos, aumente o número `V` em `sw.js` (`inspecao-minalba-v3`, `v4`...).

## O que o aplicativo faz (versão 2.0)

- Capa inicial com atalhos; checklist por tipo de inspeção e objeto, com fotos (data e hora gravadas na imagem) e assinatura na tela.
- Relatório técnico geral e por liderança, com plano de ação 5W2H, para baixar, copiar, enviar por WhatsApp ou e-mail, ou salvar em PDF.
- Histórico das inspeções e reinspeção a partir de uma inspeção anterior.
- Ações corretivas com situação, prazo, evidência e fotos; cobrança por WhatsApp.
- Painel de indicadores.
- Ajustes: backup (exportar e importar) e edição dos itens do checklist.

## Limites desta versão

- Os dados ficam no aparelho (rascunho, lideranças, fotos). Não sincroniza entre aparelhos ainda.
- Os e-mails e WhatsApp dos supervisores precisam ser cadastrados uma vez em cada aparelho.
- A fonte do texto vem do Google Fonts. Sem internet na primeira visita, o app usa a fonte padrão do aparelho.


## Login e sincronização (v2.1)

O app usa o mesmo projeto Firebase do app Ronda Elétrica (`ronda-eletrica-minalba`). Ao abrir, pede e-mail e senha. Histórico, ações, fotos e ajustes do checklist/lideranças sincronizam entre os aparelhos. Sem internet, o app continua funcionando e envia depois.

Arquivos para enviar ao GitHub: `index.html`, `sw.js`, `firebase-sdk.js` (novo) e, se quiser, os demais.

Acrescente no Firestore (Regras), dentro de `match /databases/{database}/documents { ... }`, sem apagar o que já existe:

```
match /inspecao_hist/{id} { allow read, write: if request.auth != null && request.auth.token.email.matches('.*@minalbabrasil.com.br'); }
match /inspecao_fotos/{id} { allow read, write: if request.auth != null && request.auth.token.email.matches('.*@minalbabrasil.com.br'); }
match /inspecao_cfg/{id} { allow read, write: if request.auth != null && request.auth.token.email.matches('.*@minalbabrasil.com.br'); }
```
