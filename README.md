<div align="center">

# 🦷 Ceface · Portfólio de Odontologia

**Site de apresentação para a Ceface, Centro Especializado da Face, em Jaú (SP).**
Um dente aberto em corte que você percorre ao rolar a página e que, no fim, vira o botão de agendamento.

![HTML](https://img.shields.io/badge/HTML5-semântico-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-scroll--driven-1572B6?logo=css3&logoColor=white)
![JS](https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black)
![Build](https://img.shields.io/badge/build-nenhum-success)
![Status](https://img.shields.io/badge/status-protótipo-orange)

<img src="assets/preview.png" alt="Prévia da página inicial: título à esquerda e um molar em corte à direita" width="860">

</div>

---

## 📖 Sobre

A ideia central: **um dente é o rosto em miniatura.** O visitante desce pelas camadas do dente (esmalte, dentina, polpa, raiz, osso e gengiva) e lê as especialidades da clínica em cada uma. No final, o mesmo dente vira um mapa de pontos: o ponto que a pessoa toca monta a mensagem que chega pronta no WhatsApp da clínica.

É um **protótipo de apresentação**. Textos de tratamentos, depoimentos, fotos e horários ainda precisam ser confirmados com a clínica.

## ✨ Destaques

| Recurso | Como funciona |
|---|---|
| **Dente que se monta** | Molar em SVG, camada por camada, na abertura da página. |
| **Descida pelo dente** | Capítulo fixado: cada camada acende enquanto o texto correspondente aparece, com rótulos que apontam para a anatomia. |
| **Triagem no dente** | 7 pontos clicáveis (estética, canal, fonoaudiologia, cirurgia, avaliação, ortodontia, implantes). O escolhido gera a mensagem do WhatsApp. |
| **Carrossel de depoimentos** | `scroll-snap` nativo, com botões Voltar e Avançar. |
| **Galeria da clínica** | Quatro espaços (equipe, scanner, consultório, fachada) prontos para receber fotos reais. |
| **Visita** | Endereço, mapa, telefone e Instagram. |

## 🧩 Acessibilidade e movimento

- Animações de rolagem usam `animation-timeline` dentro de `@supports`. Sem suporte, a página aparece completa e estática.
- `prefers-reduced-motion` mostra a página já finalizada, sem movimento.
- O efeito do dente que segue o cursor só liga com ponteiro fino e movimento permitido.
- SVGs com `role="img"` e `aria-label`; botões da triagem com `aria-pressed`; mensagem em `aria-live`.

## 🗂️ Estrutura

```text
PortfolioOdontologia/
├── index.html      # página única, com SVG do dente e scripts inline
├── tokens.css      # design tokens: cores (OKLCH), tipografia, espaços, easing
├── base.css        # reset e estilos base
├── styles.css      # layout, seções e animações de rolagem
├── assets/         # logo da clínica e imagem de prévia
├── v1/             # primeira versão do protótipo, guardada para comparação
├── .hallmark/      # configuração da skill de design usada na criação
└── skills-lock.json
```

## 🚀 Como rodar

Não há dependências nem etapa de build. Escolha uma opção:

```bash
# 1. Abrir direto
start index.html            # Windows
open index.html             # macOS

# 2. Servidor local (recomendado)
npx serve .
# ou
python -m http.server 8000
```

Depois acesse `http://localhost:3000` (serve) ou `http://localhost:8000` (python).

> Use um navegador recente (Chrome ou Edge 115+) para ver as animações de rolagem completas.

## 🛠️ Como personalizar

**Número do WhatsApp.** Está em `index.html`, na constante `WA_NUMBER` (formato `55` + DDD + número) e nos links `wa.me` do menu e do rodapé.

**Fotos da clínica.** Cada espaço da galeria tem um `data-slot`. Chame no console, ou em um script:

```js
hallmarkSlots({
  equipe:      "assets/equipe.jpg",
  scanner:     { src: "assets/scanner.jpg", alt: "Scanner intraoral em uso" },
  consultorio: "assets/consultorio.jpg",
  fachada:     "assets/fachada.jpg",
});
```

**Depoimentos.** Troque os três `<blockquote data-placeholder>` por frases reais, com autorização de quem escreveu.

**Pontos da triagem.** Cada botão `.hot` tem `data-val` (trecho da mensagem) e posição em `left` e `top` (%).

**Cores e fontes.** Tudo em `tokens.css`. A paleta parte do aqua do logo da clínica; as fontes são **Clash Display** (títulos) e **Satoshi** (texto), carregadas da Fontshare.

## 🎨 Design

- **Gênero:** editorial, em tons de aqua, profundo e cinético.
- **Cores:** definidas em OKLCH (`--color-paper`, `--color-brand`, `--color-pulp`, etc.).
- **Camadas do dente:** esmalte, dentina, polpa, gengiva e osso têm cada uma seu token de cor.
- Gerado com a skill [Hallmark](https://github.com/Nutlope/hallmark), registrada em `skills-lock.json`.

## 📍 Sobre a clínica

**Ceface, Centro Especializado da Face Ltda.**
Rua Paissandu, 1400, Conj. A, Centro, Jaú, SP · CEP 17201-330
📞 (14) 3624-7626 · 📷 [@clinicaceface](https://www.instagram.com/clinicaceface/)

## ✅ Pendências

- [ ] Fotos reais (equipe, scanner, consultório, fachada)
- [ ] Depoimentos reais e autorizados
- [ ] Confirmar textos de tratamentos e horários com a clínica
- [ ] Publicar (Vercel, Netlify ou GitHub Pages)

---

<div align="center">
<sub>Protótipo de apresentação · feito com HTML, CSS e JavaScript puros.</sub>
</div>
