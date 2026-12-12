<p align="center">
  <img src="assets/cover.png" width="100%" alt="Popup do Fast Paste nos temas claro e escuro" />
</p>

<h1 align="center">Fast Paste</h1>

<p align="center">Extensão de navegador para <b>salvar, organizar e colar textos reutilizáveis</b> com um clique: respostas prontas, assinaturas, endereços, trechos de código.</p>

<p align="center">
  <img src="https://img.shields.io/badge/Manifest-V3-4285F4?logo=googlechrome&logoColor=white" />
  <img src="https://img.shields.io/badge/Chrome-suportado-4285F4?logo=googlechrome&logoColor=white" />
  <img src="https://img.shields.io/badge/Firefox-suportado-FF7139?logo=firefoxbrowser&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-vanilla-F7DF1E?logo=javascript&logoColor=black" />
</p>

<p align="center">
  <a href="https://chromewebstore.google.com/detail/fast-paste-%E2%80%93-snippets-cli/ibbjdbkkblfkaiiplgpggochhogfkklk">
    <img src="https://img.shields.io/badge/Baixar_na-Chrome_Web_Store-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Baixar na Chrome Web Store" />
  </a>
</p>

> 🔒 O código-fonte é privado. Este repositório apresenta o projeto: o que ele faz, como foi construído e as decisões técnicas por trás dele.

---

## 💡 Sobre o projeto

Quem trabalha com atendimento, e-mail ou código repete os mesmos textos dezenas de vezes por dia. O **Fast Paste** guarda esses textos em categorias e os coloca na área de transferência com um clique, ou com um atalho de teclado em qualquer página.

👉 **Disponível gratuitamente na [Chrome Web Store](https://chromewebstore.google.com/detail/fast-paste-%E2%80%93-snippets-cli/ibbjdbkkblfkaiiplgpggochhogfkklk).**

## ✨ Funcionalidades

- 📋 **Copiar com um clique**: cada texto salvo vai direto para a área de transferência
- 🗂️ **Categorias** em carrossel para filtrar os textos (Atendimento, E-mail, Código...)
- 🔎 **Busca instantânea** por título e conteúdo
- ⚡ **Busca rápida em qualquer página** com `Ctrl+Shift+F` (`Cmd+Shift+F` no Mac): um overlay navegável pelo teclado, com atalho configurável
- 🙈 **Textos ocultos**: conteúdo sensível aparece mascarado na lista
- ✏️ **Criar, editar e excluir** textos com confirmação
- 🌗 **Tema claro e escuro**
- 🌍 **6 idiomas**: português, inglês, espanhol, francês, russo e mandarim
- 💾 **Dados locais**: tudo fica no armazenamento do próprio navegador, sem servidor e sem coleta de dados

## 🛠️ Stack e decisões técnicas

| Item | Detalhe |
| --- | --- |
| Plataforma | WebExtensions **Manifest V3**, compatível com Chrome e Firefox (121+) |
| Linguagem | JavaScript puro, HTML e CSS, sem frameworks nem build |
| Background | Service worker para atalhos de teclado e injeção do overlay |
| APIs | `chrome.storage`, `chrome.commands`, `chrome.scripting`, Clipboard API |
| Permissões mínimas | `clipboardWrite`, `storage`, `activeTab`, `scripting` |
| i18n | Sistema de tradução próprio, com troca de idioma em tempo real |

---

<p align="center">Desenvolvido por <a href="https://github.com/br-gabriel">Gabriel</a></p>
