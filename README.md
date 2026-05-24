# ⌘ ScopeTech — Master Plan da Computação 2026

> Ecossistema completo mapeando as 5 ramificações mais estratégicas da tecnologia: roadmaps de carreira, análise salarial regional, certificações recomendadas e referências validadas.

![Badge](https://img.shields.io/badge/Edição-2026-c8acdf?style=flat-square&labelColor=17153b)
![Badge](https://img.shields.io/badge/Áreas-5-433d8b?style=flat-square&labelColor=17153b)
![Badge](https://img.shields.io/badge/Referências-38%2B-c8acdf?style=flat-square&labelColor=17153b)
![Badge](https://img.shields.io/badge/HTML-Single%20File-433d8b?style=flat-square&labelColor=17153b)

---

## 📌 Sobre o Projeto

O **ScopeTech** é um artigo técnico interativo desenvolvido como arquivo HTML estático, sem dependências de back-end ou build tools. O objetivo é oferecer uma visão consolidada e baseada em dados do mercado de tecnologia brasileiro e global, cobrindo as trilhas de carreira mais valorizadas da indústria.

---

## 🗂️ Áreas Cobertas

| Área | Roadmap | Salários | Certificações | Referências |
|---|---|---|---|---|
| 💻 Dev. Software | ✅ | ✅ | ✅ | ✅ |
| 🤖 IA & ML | ✅ | ✅ | ✅ | ✅ |
| 📊 Data Science | ✅ | ✅ | ✅ | ✅ |
| 🔐 Cybersecurity | ✅ | ✅ | ✅ | ✅ |
| ☁️ Cloud & Redes | ✅ | ✅ | ✅ | ✅ |

---

## ✨ Funcionalidades

- **Roadmap de 4 fases** por área — Iniciante → Júnior → Pleno → Sênior, com tempo estimado e stack de ferramentas por fase
- **Análise salarial regional** — filtro por Norte/NE, Sul/Sudeste e Global (Remoto), com gráfico dinâmico em Chart.js
- **Comparativo entre áreas** — tabela com salário médio BR (Pleno), vagas abertas estimadas, dificuldade e tempo de formação
- **Certificações recomendadas** — 4 certificações por área com organização emissora
- **Base de referências validadas** — +38 fontes acadêmicas, relatórios de mercado e documentações oficiais
- **Menu mobile responsivo** — hambúrguer com navegação âncora por seção
- **Navegação suave** — scroll com offset dinâmico compensando o header fixo
- **Animação de transição** — fadeInUp ao trocar de aba

---

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| HTML5 + CSS3 | Estrutura e estilo base |
| [Tailwind CSS](https://tailwindcss.com/) (CDN) | Utility classes e responsividade |
| [Chart.js](https://www.chartjs.org/) | Gráfico de faixas salariais |
| [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) | Tipografia |
| Vanilla JavaScript | Lógica de tabs, regiões, render e scroll |

> ⚠️ **Nota:** O projeto usa o CDN do Tailwind para simplicidade. Para deploy em produção com melhor performance, recomenda-se usar o [Tailwind CLI](https://tailwindcss.com/docs/installation) para gerar apenas as classes utilizadas.

---

## 🚀 Como Usar

Não é necessário instalar nada. Basta abrir o arquivo no navegador:

```bash
# Clone o repositório
git clone https://github.com/joaorizzo0112/scopetech.git

# Abra o arquivo
cd scopetech
open ScopeTech.html        # macOS
start ScopeTech.html       # Windows
xdg-open ScopeTech.html    # Linux
```

Ou use uma extensão como **Live Server** no VS Code para desenvolvimento local.

---

## 📊 Dados e Fontes

Os salários e dados de mercado são baseados em:

- **Brasil (BRL):** faixas salariais médias por região (Norte/NE e Sul/Sudeste), nível Pleno como referência
- **Global (USD):** valores estimados para contratação remota por empresas americanas/europeias via Glassdoor, LinkedIn Salary e Levels.fyi
- **Vagas abertas:** estimativa consolidada de LinkedIn Jobs BR, Gupy, Indeed e Catho
- **Cybersecurity:** déficit estrutural de ~140k profissionais no Brasil (IDC) e ~750k necessários (Fortinet)

> Os dados são estimativas baseadas em relatórios públicos e podem variar conforme empresa, senioridade real e negociação.

---

## 📁 Estrutura do Projeto

```
scopetech/
└── ScopeTech.html     # Arquivo principal — tudo em um único arquivo
└── README.md          # Documentação do projeto
```

---

## 🗺️ Roadmap do Projeto

- [x] Roadmaps de 4 fases por área
- [x] Análise salarial com filtro regional
- [x] Certificações recomendadas por área
- [x] Comparativo entre áreas
- [x] Referências validadas com links oficiais
- [x] Responsividade mobile
- [ ] Modo claro / escuro
- [ ] Filtro por nível de senioridade no comparativo
- [ ] Versão em inglês

---

## 👤 Autor

**João Summers**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-João%20Summers-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/joãosummers/)
[![GitHub](https://img.shields.io/badge/GitHub-joaorizzo0112-181717?style=flat-square&logo=github)](https://github.com/joaorizzo0112)

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<div align="center">
  <sub>Desenvolvido com 💜 por João Summers · Edição 2026</sub>
</div>
