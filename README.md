# 💼 Projeto Portfólio | Curso em Vídeo

Este projeto é um site de portfólio desenvolvido como projeto final do curso de **HTML5 e CSS3** do **Curso em Vídeo**, ministrado pelo professor Gustavo Guanabara. É uma página única e responsiva com a minha apresentação, minhas skills, minha formação e os projetos que desenvolvi no curso, na faculdade e por conta própria, com alternância entre tema claro e escuro.

Parti do código apresentado nas aulas e o personalizei com os meus projetos, uma nova paleta para o tema escuro e transições suaves na troca de tema.

> 🚧 Este é o projeto do curso, e não o meu portfólio oficial, que será publicado em breve e mais completo.

---

## 📖 Como visualizar o projeto?

👉 [Clique aqui para acessar o portfólio](https://valdirneto34.github.io/Projeto-Portfolio/)

<p align="center">
    <img src="imagens/screenshots/troca-de-tema.gif" width="700" alt="Animação do portfólio: o tema muda de claro para escuro, a página rola até os projetos e o tema claro volta">
</p>

---

## 🚀 Tecnologias e Conceitos Aplicados

O projeto usa **HTML5, CSS3 e JavaScript puros**, sem frameworks. Os principais destaques são:

* **Tema claro e escuro:** As cores ficam em variáveis CSS no `:root`, e a classe `escuro` no `body` redefine essas variáveis. A preferência é salva no `localStorage` e restaurada ao reabrir a página.
* **Transições suaves:** Fundos, textos e bordas mudam de cor gradualmente na troca de tema.
* **Grid Layout e Flexbox:** O Grid organiza a estrutura da página e a seção de skills; o Flexbox organiza o menu, a formação e os cards de projetos.
* **Design responsivo:** O layout começa pelo celular e se reorganiza em duas colunas a partir de `768px`, com uma media query.
* **Menu e ficha fixos:** O `position: sticky` mantém o menu visível durante a rolagem e, em telas maiores, também a ficha de apresentação.
* **CSS Nesting:** Uso de regras aninhadas no efeito de `hover` dos cards de formação.
* **Rolagem suave:** O JavaScript leva cada link do menu até a seção correspondente, descontando a altura do cabeçalho.
* **Font Awesome:** Ícones no menu, nos títulos, nas skills e nas redes sociais.

---

## 🧩 Projetos em Exibição

| Projeto | Origem |
|---|---|
| [Envase Automatizado de Iogurte](https://github.com/valdirneto34/envase-iogurte-arduino) | Trabalho de Conclusão de Curso (TCC) |
| [Gerenciamento Escolar](https://github.com/valdirneto34/GerenciamentoEscolar-WinForms) | Faculdade (Linguagem de Programação 2), em dupla |
| [Clínica Vet](https://github.com/valdirneto34/Projeto-ClinicaVet) | Faculdade (Desenvolvimento Web 1) |
| [BuscaCEP](https://github.com/valdirneto34/Projeto-BuscaCEP) | Exercício da faculdade, aprimorado por conta própria |
| [Imagelite](https://github.com/valdirneto34/monorepo-imagelite) | Curso full-stack |
| [Bridgerton](https://github.com/valdirneto34/Projeto-Bridgerton) | Por conta própria |
| [Login](https://github.com/valdirneto34/Projeto-Login) | Curso em Vídeo, módulo 4 |
| [Redes Sociais](https://github.com/valdirneto34/Projeto-Social) | Curso em Vídeo, módulo 4 |
| [Cordel](https://github.com/valdirneto34/Projeto-Cordel) | Curso em Vídeo, módulo 3 |
| [Android](https://github.com/valdirneto34/Projeto-Android) | Curso em Vídeo, módulo 2 |

---

## 📂 Estrutura de Arquivos

* `index.html`: Estrutura da página, com a ficha de apresentação, o vídeo, as skills, a formação e os projetos.
* `estilos/style.css`: Variáveis de cor, temas, layout, transições e media query.
* `scripts/script.js`: Alternância e persistência do tema e rolagem suave do menu.
* `imagens/`: Foto de perfil, imagens dos projetos e screenshots.

---

## 🛠️ Como rodar localmente?

1. Clone este repositório em sua máquina:
   ```bash
   git clone https://github.com/valdirneto34/Projeto-Portfolio
   ```
2. Abra a pasta em um servidor local, como a extensão **Live Server** do VS Code. O `script.js` é carregado como módulo, e o navegador bloqueia módulos quando o `index.html` é aberto diretamente do disco.

---

## 📸 Screenshots do Projeto

<p align="center">
    <strong>☀️ Tema Claro</strong><br>
    <img src="imagens/screenshots/skills-claro.png" width="700" alt="Skills e formação no tema claro">
    <img src="imagens/screenshots/projetos-claro.png" width="700" alt="Seção de projetos no tema claro">
</p>

<p align="center">
    <strong>🌙 Tema Escuro</strong><br>
    <img src="imagens/screenshots/skills-escuro.png" width="700" alt="Skills e formação no tema escuro">
    <img src="imagens/screenshots/projetos-escuro.png" width="700" alt="Seção de projetos no tema escuro">
</p>

<p align="center">
    <strong>📱 Celular</strong><br>
    <img src="imagens/screenshots/celular-claro.png" width="300" alt="Projetos no celular, no tema claro">
    <img src="imagens/screenshots/celular-escuro.png" width="300" alt="Projetos no celular, no tema escuro">
</p>

---

## 👨‍💻 Autor

**Valdir Neto**  
Estudante de Sistemas de Informação no IFMG-SJE.
