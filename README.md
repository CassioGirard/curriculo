# Currículo Virtual - Cassio Girard

Página de currículo virtual inovadora e moderna, focada em **Automações, RPA e Inteligência Artificial**, com design único e interativo, hospedada no GitHub Pages.

## 📋 Sobre

Este é um currículo virtual moderno e inovador, criado com HTML, CSS e JavaScript puro, com animações avançadas e design focado em tecnologia. O site destaca expertise em:
- 🤖 **RPA (Robotic Process Automation)**
- ⚙️ **Automações de Processos**
- 🧠 **Inteligência Artificial**
- 🔬 **P&D e Prototipagem**

O site inclui:
- ✨ Animações CSS e JavaScript avançadas
- 🎨 Design moderno com paleta de cores profissional (cinza e azul)
- 📱 Totalmente responsivo com menu adaptativo
- 🚀 Otimizado para GitHub Pages
- 🎯 Navegação lateral colapsável
- 🎴 Cards 3D com efeitos de profundidade
- 📐 Grid assimétrico (Masonry style)
- 🌊 Efeitos parallax sutis
- ⚡ Micro-interações em todos os elementos

## 🚀 Como Fazer Deploy no GitHub Pages

### Passo 1: Criar Repositório no GitHub

1. Acesse [GitHub](https://github.com) e faça login
2. Clique em "New repository" (Novo repositório)
3. Nomeie o repositório (ex: `curriculo` ou `cassio-girard`)
4. Marque como **Público** (necessário para GitHub Pages gratuito)
5. **NÃO** marque "Initialize with README" (já temos um)
6. Clique em "Create repository"

### Passo 2: Enviar Arquivos para o GitHub

No terminal, execute os seguintes comandos:

```bash
# Inicializar repositório Git (se ainda não foi feito)
git init

# Adicionar todos os arquivos
git add .

# Fazer commit
git commit -m "Adiciona currículo virtual"

# Adicionar repositório remoto (substitua SEU-USUARIO pelo seu username do GitHub)
git remote add origin https://github.com/SEU-USUARIO/curriculo.git

# Enviar para o GitHub
git branch -M main
git push -u origin main
```

### Passo 3: Ativar GitHub Pages

1. No repositório no GitHub, vá para **Settings** (Configurações)
2. Role até a seção **Pages** (no menu lateral esquerdo)
3. Em **Source** (Fonte), selecione:
   - Branch: `main`
   - Folder: `/ (root)`
4. Clique em **Save** (Salvar)

### Passo 4: Acessar seu Currículo

Após alguns minutos, seu currículo estará disponível em:
```
https://SEU-USUARIO.github.io/curriculo/
```

Substitua `SEU-USUARIO` pelo seu username do GitHub e `curriculo` pelo nome do seu repositório.

## ✏️ Personalização

### Editar Informações

Abra o arquivo `index.html` e edite as seguintes seções:

1. **Cabeçalho**: Nome, subtítulo e links de contato
2. **Sobre**: Seção "Sobre" com sua descrição profissional
3. **Experiência Profissional**: Adicione ou remova itens de experiência
4. **Educação**: Adicione suas formações acadêmicas
5. **Habilidades**: Atualize as tags de habilidades
6. **Contato**: Atualize email, telefone e links

### Personalizar Cores

No arquivo `index.html`, dentro da tag `<style>`, você pode alterar as variáveis CSS no início:

```css
:root {
    --primary: #3b82f6;      /* Azul suave - destaque/links */
    --secondary: #60a5fa;    /* Azul claro - secundário */
    --accent: #2563eb;       /* Azul escuro - acentos */
    --dark: #0f0f0f;         /* Cinza escuro - fundo */
    --dark-light: #1a1a1a;   /* Cinza médio - seções */
    --section-bg: #2a2a2a;   /* Cinza médio - seções alternadas */
    --card-bg: #3a3a3a;      /* Cinza claro - cartões/blocos */
    --text: #ffffff;         /* Branco - texto principal */
    --text-muted: #d1d5db;   /* Cinza claro - texto secundário */
}
```

### Animações e Efeitos

O site inclui várias animações e efeitos inovadores:

- **Partículas flutuantes** no fundo
- **Fade-in** e **slide-in** nas seções ao rolar
- **Cards 3D** com rotação e profundidade no hover
- **Grid assimétrico** (Masonry) para seção de expertise
- **Efeitos parallax** sutis nas seções
- **Micro-interações** em botões, tags e cards
- **Timeline animada** na seção de experiência
- **Navegação lateral colapsável** com animação suave

### Navegação Lateral

O menu lateral possui funcionalidades especiais:

- **Estado inicial**: Recolhido (apenas ícones visíveis)
- **Expansão**: Clique no botão toggle ou passe o mouse sobre o menu
- **Animação**: Transição suave com efeito de largura e opacidade
- **Responsivo**: No mobile, vira menu inferior horizontal

### Adicionar Foto

Para adicionar uma foto no cabeçalho:

1. Adicione uma pasta `images` no repositório
2. Coloque sua foto lá (ex: `images/foto.jpg`)
3. No HTML, dentro do `<header class="hero">`, adicione antes do `<h1>`:

```html
<img src="images/foto.jpg" alt="Cassio Girard" style="width: 150px; height: 150px; border-radius: 50%; margin-bottom: 20px; border: 4px solid rgba(59, 130, 246, 0.3);">
```

## 🎨 Características Inovadoras

### Design Moderno
- **Paleta profissional**: Cinza escuro, médio e claro com azul suave
- **Glassmorphism**: Efeitos de vidro fosco nos cards
- **Sombras dinâmicas**: Efeitos de profundidade e elevação
- **Gradientes sutis**: Transições suaves de cor

### Interatividade
- **Cards 3D**: Rotação e elevação no hover com perspectiva
- **Micro-interações**: Animações em todos os elementos clicáveis
- **Hover effects**: Transformações e brilhos ao passar o mouse
- **Scroll animations**: Elementos aparecem suavemente ao rolar

### Navegação
- **Menu lateral colapsável**: Economiza espaço e mantém navegação acessível
- **Indicador ativo**: Mostra a seção atual automaticamente
- **Scroll suave**: Navegação fluida entre seções
- **Responsivo**: Adapta-se perfeitamente a mobile

### Layout
- **Grid assimétrico**: Cards de tamanhos diferentes para visual dinâmico
- **Timeline vertical**: Linha do tempo interativa para experiência
- **Seções parallax**: Efeito de profundidade ao rolar
- **Espaçamento inteligente**: Layout otimizado para leitura

## 📱 Responsividade

O currículo é totalmente responsivo e se adapta a diferentes tamanhos de tela:

- **Desktop (1200px+)**: Menu lateral completo, grid assimétrico, todos os efeitos
- **Tablet (768px - 1199px)**: Layout adaptado, menu lateral funcional
- **Mobile (< 768px)**: Menu inferior horizontal, grid em coluna única, timeline adaptada

### Ajustes Mobile
- Menu lateral vira menu inferior fixo
- Cards em layout vertical
- Timeline adaptada para mobile
- Espaçamento otimizado para evitar corte de conteúdo
- Textos e botões redimensionados

## 🔄 Atualizar Conteúdo

Sempre que quiser atualizar o currículo:

1. Edite o arquivo `index.html`
2. No terminal, execute:
```bash
git add index.html
git commit -m "Atualiza informações do currículo"
git push
```

As alterações estarão disponíveis no GitHub Pages em alguns minutos.

## 🛠️ Tecnologias Utilizadas

- **HTML5**: Estrutura semântica
- **CSS3**: Animações, grid, flexbox, transformações 3D
- **JavaScript**: Interatividade, scroll animations, parallax
- **Google Fonts**: Tipografia Inter
- **Unsplash**: Imagens de alta qualidade

## 📄 Licença

Este projeto é de uso pessoal. Sinta-se livre para usar como base para seu próprio currículo.

## 📧 Contato

- **LinkedIn**: [linkedin.com/in/cassio-girard/](https://www.linkedin.com/in/cassio-girard/)
- **Email**: cassiodacostagirard@gmail.com
- **WhatsApp**: (51) 99462-5167

