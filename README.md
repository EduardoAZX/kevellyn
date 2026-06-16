# Dra. Kevellyn · Landing Page

Landing page estática (HTML + CSS, sem framework) para captação de leads da
**Dra. Kevellyn · Harmonização Facial & Corporal**.

---

## 📁 Estrutura de arquivos

```
Kevellyn/
├── index.html              → página principal (hero, antes/depois, formulário, sobre, FAQ)
├── obrigado.html           → página de agradecimento (pós-envio do formulário)
├── styles.css              → todos os estilos (tokens de tema, layout, responsivo)
├── .htaccess               → regras de URL (remove .html, serve em subpasta)
├── assets/                 → imagens da Taise (NÃO usadas — substituídas por placeholders)
├── meta-capi/              → Pixel + CAPI em PHP puro (versão p/ a landing estática)
│   ├── capi.php
│   └── capi.js
├── meta-pixel-geovana/     → mesma integração, mas como plugin WordPress (herdado)
│   ├── meta-pixel-geovana.php
│   └── capi.js
└── meta-pixel-geovana.zip  → o plugin WordPress compactado, pronto p/ instalar
```

> ⚠️ Há **duas implementações** do Pixel/CAPI na pasta (`meta-capi` em PHP puro e
> `meta-pixel-geovana` como plugin WordPress). Use **uma** conforme onde a página
> roda — ver seção Rastreamento e Pendências.

---

## 🖼️ Imagens (placeholders)

As fotos originais (da Dra. Taise) **não são mais exibidas**. Todas as imagens do
site (3 cards de antes/depois, foto da doutora e fundo do hero) foram trocadas por
**placeholders em gradiente dourado** com o rótulo "Foto em breve".

- Os arquivos `.png` da Taise continuam na pasta `assets/`, mas **não são referenciados**
  por nenhum HTML/CSS.
- Quando as fotos da Dra. Kevellyn chegarem, basta inserir as novas imagens e
  reconectar os trechos (cards em `index.html` e o `.hero-bg-img` em `styles.css`).

---

## 🚀 Como o site é publicado (IMPORTANTE)

O site **não fica na raiz do domínio**. Ele é enviado para uma **subpasta** dentro
de `public_html`, ao lado de um **WordPress que ocupa a raiz** (mesmo modelo dos
outros projetos).

```
public_html/
├── (WordPress: wp-admin, wp-content, wp-includes, ...)  ← raiz do domínio
└── subpasta/        ← AQUI vão os arquivos desta landing
    ├── index.html
    ├── obrigado.html
    ├── styles.css
    ├── .htaccess
    ├── assets/
    └── meta-capi/   (se usar o Pixel via PHP puro)
```

Portanto a landing abre em `dominio.com.br/subpasta/` e a página de obrigado em
`dominio.com.br/subpasta/obrigado`. **Testar `/obrigado` na raiz dá 404** — lá é o
WordPress, não esta landing.

> Ao subir arquivos, envie **todos** (incl. `.htaccess`, que é oculto — ligue
> "mostrar arquivos ocultos" no Gerenciador de Arquivos/FTP).

---

## 🔗 .htaccess · URLs limpas

O `.htaccess` faz, com caminhos **relativos** (funciona em qualquer subpasta e nunca
redireciona pra raiz / WordPress):

1. Remove a extensão: `/subpasta/obrigado.html` → `/subpasta/obrigado`
2. Serve internamente o arquivo: `/subpasta/obrigado` entrega `obrigado.html`

Há também um bloco de **forçar HTTPS comentado** — só descomente **depois** que o
SSL estiver instalado no painel da hospedagem (senão o site fica inacessível).

---

## 📨 Formulário → Make → Planilha

O formulário (`#contactForm` no `index.html`) envia por `fetch` (POST JSON) para um
**webhook do Make**:

```
https://hook.us2.make.com/cjxjnd5wr41srcaf3bjtu8smsohiwym8
```

Campos enviados no payload:

| Campo          | Origem                             |
|----------------|------------------------------------|
| `nome`         | input `#form-name`                 |
| `telefone`     | input `#form-whatsapp`             |
| `email`        | input `#form-email`                |
| `procedimento` | select `#form-procedure`           |
| `origem`       | URL da página                      |
| `data`         | data do envio (ex: `12 jun. 2026`) |
| `hora`         | hora do envio (ex: `09h30`)        |

Opções do select de procedimento: **Full Face / Harmonização Facial · Lábios ·
Harmonização Glútea · Bioestimuladores de Colágeno · Outro / Não sei ainda**.

O mapeamento desses campos para as colunas da planilha (Google Sheets) é feito
**dentro do cenário do Make**, não no código.

Após o envio bem-sucedido, o usuário é redirecionado para **`obrigado`** (URL limpa).

---

## 🙏 Página de obrigado

`obrigado.html` mostra a confirmação e um botão **"Falar pelo WhatsApp agora"**
(`wa.me/...`) com mensagem pré-preenchida, além de um botão "Voltar para o site".

---

## 🎨 Tema e identidade visual

- Tema **escuro por padrão** (`<html data-theme="dark">`).
- A preferência do usuário é salva em `localStorage` na chave `kevellyn-theme`.
- Botão de alternância (sol/lua) no menu — o tema claro continua disponível.
- **Paleta dourada/ouro** em degradê (token `--gold-grad`):
  - Dourado `#d4af55` · soft `#e8cc7f` · deep `#9c7a2e`, sobre fundo escuro `#0a0908`.
- Fontes: **Playfair Display** (títulos, serifada) + **Montserrat** (texto).

---

## 📊 Rastreamento

- **Google Tag Manager:** container `GTM-KVJVVKHN` no `<head>`.
- **Meta Pixel + Conversions API:** instalado. Pixel ID `935011722874678`.
  - Dispara **PageView** e **Lead** (após o envio bem-sucedido do formulário) com
    **deduplicação por `event_id`** (navegador + CAPI), faz **hash SHA-256** do
    e-mail/telefone no navegador e tem **rate limiting** por IP.
  - O **token da CAPI fica só no servidor**, nunca no navegador.

Há **duas formas** prontas na pasta — escolha conforme onde a página é servida:

| Cenário                                  | Use                          | Como                                                                 |
|------------------------------------------|------------------------------|----------------------------------------------------------------------|
| Landing estática em subpasta              | `meta-capi/` (PHP puro)       | Subir a pasta junto da landing; o `index.html` já chama `capi.js` e o `<head>` tem o Pixel. |
| Página rodando no WordPress da raiz       | `meta-pixel-geovana.zip` (WP) | WP Admin → Plugins → Adicionar novo → Enviar plugin → Ativar.        |

> Não use as duas ao mesmo tempo na mesma página (dispararia o evento em duplicidade
> sem o mesmo `event_id`).

---

## ✅ Pendências / a confirmar

- [ ] **Fotos da Dra. Kevellyn** — hoje o site usa placeholders. Inserir as imagens
      reais (antes/depois, foto da doutora, fundo do hero).
- [ ] **Número de WhatsApp da Kevellyn** — o `obrigado.html` está com `5544998400615`
      (placeholder herdado de outros projetos). Trocar pelo número real.
- [ ] **Webhook do Make** — confirmar se o webhook é mesmo da Kevellyn (é o mesmo de
      outro projeto; pode ser cópia a revisar).
- [ ] **Domínio + subpasta de produção** — confirmar a URL de publicação.
- [ ] **SSL** — confirmar certificado ativo antes de descomentar o "forçar HTTPS".
- [ ] **GTM** — confirmar se o container `GTM-KVJVVKHN` é mesmo da Kevellyn (mesmo ID
      usado em outros projetos; pode ser cópia a revisar).
- [ ] **Token da CAPI** — se aparecer em texto puro, gerar token novo no Gerenciador
      de Eventos e substituir.
- [ ] **Escolher UMA implementação do Pixel** — `meta-capi` (PHP puro) p/ a landing
      estática, OU o plugin WordPress; remover a que não for usada para evitar confusão.
- [ ] **Renomear o plugin WordPress** — a pasta `meta-pixel-geovana/` e o `.zip` ainda
      têm o nome de outro projeto; renomear se for usado para a Kevellyn.

---

## 🛠️ Rodar localmente

Sirva a pasta com um servidor estático (ex.: `python -m http.server`).
Obs.: o servidor estático local **ignora o `.htaccess`**, então as URLs limpas
(`/obrigado` sem `.html`) só funcionam no servidor de produção (Apache). O endpoint
PHP (`meta-capi/capi.php`) também só roda num servidor com PHP.
