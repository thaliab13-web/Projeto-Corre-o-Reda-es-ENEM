# Sistema de Avaliação de Redações ENEM - HTML/CSS Acessível

Este é um protótipo estático em **HTML e CSS puro** do sistema de avaliação de redações ENEM, desenvolvido com foco em **acessibilidade** e **código limpo**.

## 📁 Arquivos do Projeto

O projeto contém **4 páginas HTML** + **1 arquivo CSS externo**:

### Arquivos HTML
1. **index.html** - Página de Login
2. **cadastro.html** - Página de Cadastro de Estudante
3. **dashboard.html** - Página de Envio de Redação
4. **analise.html** - Página de Análise da Redação

### Arquivo CSS
- **estilos.css** - Folha de estilos externa (todas as páginas usam este arquivo)

## ♿ Recursos de Acessibilidade

Este projeto foi desenvolvido pensando em **pessoas com deficiência visual** e segue as diretrizes WCAG:

### ✅ HTML Semântico
- Tags apropriadas: `<header>`, `<main>`, `<nav>`, `<section>`, `<article>`, `<aside>`
- Estrutura hierárquica correta de títulos (H1, H2, H3, H4, H5, H6)
- Uso de `<fieldset>` e `<legend>` para grupos de formulários

### ✅ ARIA (Accessible Rich Internet Applications)
- `role="banner"` - Cabeçalho principal
- `role="main"` - Conteúdo principal
- `role="navigation"` - Navegação
- `role="button"` - Botões (links que funcionam como botões)
- `role="progressbar"` - Barras de progresso
- `role="status"` - Informações de status
- `role="separator"` - Divisores visuais
- `aria-label` - Rótulos descritivos
- `aria-labelledby` - Associação com títulos
- `aria-describedby` - Descrições detalhadas
- `aria-required` - Campos obrigatórios
- `aria-live="polite"` - Atualizações dinâmicas
- `aria-hidden="true"` - Elementos decorativos (ícones SVG)

### ✅ Foco Visível
- Todos os elementos interativos têm outline de foco verde (#16a34a)
- Offset de 2px para melhor visualização
- Estados `:focus` e `:focus-visible` estilizados

### ✅ Contraste de Cores
- Texto principal: preto (#000) sobre branco
- Cor de destaque: verde (#16a34a) com bom contraste
- Todos os textos respeitam proporção mínima WCAG AA (4.5:1)

### ✅ Texto Alternativo
- Todas as imagens possuem atributo `alt` descritivo
- Ícones decorativos marcados com `aria-hidden="true"`

### ✅ Navegação por Teclado
- Todos os elementos interativos são navegáveis via Tab
- Links e botões acessíveis por Enter/Space
- Ordem lógica de tabulação

### ✅ Classe Utilitária
- `.visualmente-oculto` - Esconde visualmente mas mantém para leitores de tela

## 🎯 Nomes de Classes e IDs em Português

Todas as classes CSS foram nomeadas em **português claro** para facilitar o entendimento:

### Containers
- `.container-principal` - Container principal (max-width: 480px)
- `.container-largo` - Container largo (max-width: 800px)
- `.container-completo` - Container completo (max-width: 1440px)
- `.container-logo` - Container da logo
- `.container-area-texto` - Container da área de texto

### Cabeçalho
- `.cabecalho` - Cabeçalho da página
- `.cabecalho-conteudo` - Conteúdo do cabeçalho
- `.cabecalho-esquerda` - Lado esquerdo do cabeçalho
- `.cabecalho-botoes` - Botões do cabeçalho
- `.titulo-principal-cabecalho` - Título principal no cabeçalho

### Cartões
- `.cartao-login` - Cartão de login
- `.cartao-cadastro` - Cartão de cadastro
- `.cartao-redacao` - Cartão da redação
- `.cartao-nota` - Cartão da nota
- `.cartao-competencia` - Cartão de competência
- `.cartao-informacao` - Cartão informativo

### Títulos
- `.titulo-pagina` - Título principal da página (H1/H2)
- `.subtitulo-pagina` - Subtítulo da página
- `.titulo-secao` - Título de seção
- `.titulo-cartao` - Título de cartão
- `.titulo-competencia` - Título de competência
- `.titulo-feedback` - Título de feedback

### Formulários
- `.grupo-formulario` - Grupo de campo de formulário
- `.label-formulario` - Rótulo de campo
- `.campo-formulario` - Campo de entrada (input/textarea)
- `.linha-formulario` - Linha com 2 campos lado a lado

### Botões
- `.botao-primario` - Botão principal (verde)
- `.botao-secundario` - Botão secundário (branco com borda verde)
- `.botao-cabecalho` - Botão no cabeçalho
- `.botao-voltar` - Botão de voltar
- `.botao-enviar` - Botão de enviar
- `.botao-acao-grande` - Botão de ação grande
- `.botao-acao-verde` - Botão verde
- `.botao-acao-branco` - Botão branco

### Opções de Seleção
- `.grupo-opcoes` - Grupo de opções radio/checkbox
- `.opcao-radio` - Opção de radio button
- `.opcao-checkbox` - Opção de checkbox

### Competências
- `.item-competencia` - Item de competência
- `.cabecalho-item-competencia` - Cabeçalho do item
- `.pontuacao-competencia` - Pontuação da competência
- `.numero-pontuacao` - Número da pontuação
- `.pontuacao-maxima` - Pontuação máxima
- `.rolagem-competencias` - Área com scroll

### Barras e Progresso
- `.barra-progresso` - Barra de progresso
- `.preenchimento-progresso` - Preenchimento da barra
- `.barra-inferior` - Barra de informações inferior
- `.item-barra` - Item da barra

### Feedback
- `.secao-feedback` - Seção de feedback
- `.texto-feedback` - Texto de feedback
- `.lista-pontos` - Lista de pontos
- `.item-ponto` - Item de ponto
- `.marcador-ponto` - Marcador (bolinha)
- `.marcador-verde` - Marcador verde
- `.marcador-azul` - Marcador azul
- `.texto-ponto` - Texto do ponto

### Grids e Layouts
- `.grid-conteudo` - Grid de 2 colunas (2fr 1fr)
- `.grid-cartoes` - Grid de cartões (1fr 1fr)
- `.grid-pontos` - Grid de pontos fortes/melhorar

### Dicas
- `.lista-dicas` - Lista de dicas
- `.item-dica` - Item de dica
- `.icone-dica` - Ícone da dica
- `.texto-dica` - Texto da dica

### Diversos
- `.divisor` - Divisor horizontal
- `.divisor-texto` - Divisor com texto ("ou")
- `.etiqueta` - Etiqueta (badge)
- `.logo` - Logo da instituição
- `.imagem-redacao` - Imagem da redação
- `.rodape-redacao` - Rodapé do cartão de redação
- `.data-redacao` - Data da redação

## 🚀 Como Usar

### Opção 1: Abrir diretamente no navegador
1. Baixe todos os arquivos (.html + .css)
2. Mantenha todos na mesma pasta
3. Clique duas vezes em `index.html`
4. Navegue entre as páginas usando os links

### Opção 2: Usar um servidor local (Python)
```bash
# Navegue até a pasta dos arquivos
cd caminho/para/pasta

# Python 3
python -m http.server 8000

# Ou Python 2
python -m SimpleHTTPServer 8000
```
Depois abra: `http://localhost:8000`

### Opção 3: Usar extensão do VS Code
1. Instale a extensão "Live Server"
2. Clique direito em `index.html`
3. Selecione "Open with Live Server"

## 📋 Fluxo de Navegação

```
index.html (Login)
    ├─> cadastro.html (Cadastro) ──> volta para index.html
    └─> dashboard.html (Enviar Redação)
            ├─> analise.html (Análise)
            └─> index.html (Sair/Logout)
```

**Nota:** A página de histórico foi removida conforme solicitado.

## 🎨 Estrutura do CSS (estilos.css)

O arquivo CSS está organizado em seções comentadas:

1. **Reset e Configurações Globais**
2. **Layout - Containers Principais**
3. **Cabeçalho (Header)**
4. **Logo e Identidade Visual**
5. **Cartões (Cards)**
6. **Títulos e Textos**
7. **Formulários**
8. **Opções de Seleção (Radio e Checkbox)**
9. **Botões**
10. **Área de Texto e Upload**
11. **Barra de Informações**
12. **Grids e Layouts**
13. **Seções Específicas**
14. **Rolagem de Competências**
15. **Itens de Competência**
16. **Barra de Progresso**
17. **Feedback e Pontos**
18. **Listas e Dicas**
19. **Nota e Pontuação**
20. **Imagem da Redação**
21. **Divisor e Separadores**
22. **Links e Navegação**
23. **Botões de Ação Inferior**
24. **Responsividade - Tablets**
25. **Responsividade - Mobile**
26. **Utilitários de Acessibilidade**

## 📱 Responsividade

O layout se adapta automaticamente:

| Tamanho | Comportamento |
|---------|---------------|
| **Desktop** (> 1024px) | Layout com 2-3 colunas, espaçamento completo |
| **Tablet** (768px - 1024px) | Grid adapta para 1 coluna |
| **Mobile** (< 768px) | Cards empilhados, textos de botões ocultos, padding reduzido |

## 🎨 Paleta de Cores

| Cor | Código | Uso |
|-----|--------|-----|
| **Verde Principal** | `#16a34a` | Botões, links, destaques |
| **Verde Escuro** | `#15803d` | Hover em botões |
| **Azul** | `#2e0bf6` | Pontuações, progresso |
| **Vermelho** | `#ff1414` | Alertas (contador de palavras) |
| **Preto** | `#000` | Texto principal |
| **Cinza Claro** | `#e5e7eb` | Bordas |
| **Fundo Claro** | `#f0fdf4` | Gradiente de fundo |
| **Fundo Neutro** | `#f5f7fa` | Página de análise |

## 🔍 Testando Acessibilidade

### Teste com Leitor de Tela
- **Windows:** NVDA (gratuito) ou JAWS
- **Mac:** VoiceOver (integrado)
- **Linux:** Orca

### Teste de Navegação por Teclado
1. Use a tecla **Tab** para navegar entre elementos
2. Use **Shift+Tab** para voltar
3. Use **Enter** ou **Space** para ativar links/botões
4. Verifique se o foco é visível

### Validadores Online
- [WAVE Web Accessibility Evaluation Tool](https://wave.webaim.org/)
- [axe DevTools](https://www.deque.com/axe/devtools/)
- [W3C HTML Validator](https://validator.w3.org/)

## ⚠️ Limitações (HTML Estático)

Como não há JavaScript:
- ❌ Formulários não validam dados
- ❌ Upload de arquivos não funciona
- ❌ Contadores (palavras/tempo) são estáticos
- ❌ Sem armazenamento de dados
- ❌ Sem autenticação real

Para sistema funcional completo:
- ✅ Adicionar JavaScript para interatividade
- ✅ Implementar backend (Node.js, PHP, Python)
- ✅ Conectar banco de dados (MySQL, PostgreSQL)
- ✅ Sistema de autenticação JWT
- ✅ API para correção de redações

## 📚 Recursos de Aprendizado

### HTML Semântico
- [MDN - HTML Semântico](https://developer.mozilla.org/pt-BR/docs/Glossary/Semantics#sem%C3%A2ntica_em_html)
- [W3C - HTML5](https://www.w3.org/TR/html5/)

### Acessibilidade
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [MDN - Acessibilidade](https://developer.mozilla.org/pt-BR/docs/Web/Accessibility)

### CSS
- [MDN - CSS](https://developer.mozilla.org/pt-BR/docs/Web/CSS)
- [CSS Grid Guide](https://css-tricks.com/snippets/css/complete-guide-grid/)

## 🤝 Contribuindo

Se você identificar melhorias de acessibilidade ou encontrar problemas:

1. Verifique se o código HTML é válido
2. Teste com leitores de tela
3. Verifique contraste de cores
4. Teste navegação por teclado
5. Documente suas sugestões

## 📄 Licença

Protótipo educacional - Sistema de Avaliação de Redações ENEM

---

**Desenvolvido com foco em acessibilidade**  
**Tecnologias:** HTML5 + CSS3  
**Versão:** 2.0 - CSS Externo e Acessível  
**Última atualização:** 2026
