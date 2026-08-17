# Como colocar o Projeto Praia no seu iPhone

O iPhone não abre arquivos HTML direito: o app Arquivos mostra uma pré-visualização
que **não roda o app**, e o Safari não consegue abrir arquivo salvo no aparelho.
A solução é o app ficar num endereço na internet. São uns 3 minutos, uma vez só.

O jeito mais simples é o GitHub Pages — e você já tem conta no GitHub (`thaisalca-png`).
**Faça pelo computador**, é bem mais fácil que pelo celular.

---

## Passo a passo

**1. Criar o repositório**

- Entre em <https://github.com/new>
- Em *Repository name*, escreva: `projeto-praia`
- Deixe marcado **Public** (o GitHub só oferece site grátis em repositório público)
- Clique em **Create repository**

**2. Enviar os arquivos**

- Na página que abrir, clique em **uploading an existing file**
- Arraste **todos** os arquivos desta pasta de uma vez:
  `index.html`, `manifest.webmanifest`, `sw.js`, `icon-180.png`, `icon-192.png`,
  `icon-512.png`, `favicon-32.png`
- Clique em **Commit changes**

**3. Ligar o site**

- No repositório, vá em **Settings** (engrenagem no topo)
- No menu da esquerda, clique em **Pages**
- Em *Source*, escolha **Deploy from a branch**
- Em *Branch*, escolha **main** e a pasta **/ (root)**. Clique em **Save**
- Espere 1 ou 2 minutos e recarregue a página. Vai aparecer o endereço:

  **https://thaisalca-png.github.io/projeto-praia/**

**4. Instalar no celular**

- Abra esse endereço no **Safari** do iPhone
- Toque no botão de compartilhar (o quadrado com a seta para cima)
- Escolha **Adicionar à Tela de Início**
- Pronto: vira um ícone de pôr do sol na sua tela, abre em tela cheia,
  guarda os seus dados e funciona sem internet

---

## Coisas que vale saber

- **Quem tem o endereço consegue abrir.** O repositório público aparece no seu perfil
  do GitHub. O app tem observações dos seus exames (vitamina D, LDL, creatinina).
  Se preferir, me peça a versão sem essas informações.
- **Seus registros diários não vão para a internet.** Peso, cintura, refeições e
  cargas ficam salvos só no navegador do seu celular. Ninguém que abrir o endereço
  vê os seus números — vê o app vazio.
- **Faça backup.** Na aba Guia tem o botão *Copiar backup*. Use antes de trocar de
  celular ou limpar o navegador.
- **Para apagar tudo depois da viagem:** Settings → General → role até o fim →
  *Delete this repository*.

---

## Se preferir não publicar

- **No computador:** é só dar dois cliques no `index.html`. Funciona perfeitamente
  no Chrome, no Edge e no Firefox, sem publicar nada.
- **No iPhone, sem publicar:** instale o app gratuito **Documents** (da Readdle),
  coloque o `index.html` dentro dele e abra por lá — o navegador interno do
  Documents roda o app. Só confira se os dados continuam salvos ao fechar e abrir;
  se não continuarem, o caminho é mesmo publicar.
