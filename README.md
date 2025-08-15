# 👑 REINADO

Um jogo de decisões medievais com IA generativa, inspirado no Reigns. Governe seu reino tomando decisões sábias e mantenha o equilíbrio entre os 4 poderes: Religião, Militar, Economia e Povo.

## 🎮 Características

- **IA Generativa**: Eventos únicos gerados pela API do Google Gemini
- **Narrativas Épicas**: Histórias contextuais e envolventes
- **Sistema de Conquistas**: 20 badges para desbloquear
- **Estatísticas Detalhadas**: Gráficos e análises de performance
- **Modo Escuro/Claro**: Interface adaptável
- **Efeitos Visuais**: Animações e partículas
- **Sistema de Áudio**: Sons sintéticos e música ambiente

## 🚀 Deploy na Vercel

### Método 1: Deploy Direto
1. Faça fork deste repositório
2. Conecte sua conta GitHub à Vercel
3. Importe o projeto na Vercel
4. Configure a variável de ambiente `GEMINI_API_KEY`
5. Deploy automático!

### Método 2: Vercel CLI
```bash
# Instalar Vercel CLI
npm i -g vercel

# Fazer login
vercel login

# Deploy
vercel
```

## 🔧 Configuração

### Variáveis de Ambiente
Configure na Vercel:
- `GEMINI_API_KEY`: Sua chave da API do Google Gemini

### Arquivos de Configuração
- `vercel.json`: Configurações de deploy
- `package.json`: Metadados do projeto

## 🛠️ Desenvolvimento Local

```bash
# Clonar repositório
git clone https://github.com/winsparrow/reino-das-decisoes.git
cd reino-das-decisoes

# Servir localmente
python -m http.server 8000
# ou
npm run dev

# Abrir no navegador
open http://localhost:8000
```

## 📁 Estrutura do Projeto

```
reino-das-decisoes/
├── index.html          # Página principal
├── script.js           # Lógica do jogo e IA
├── style.css           # Estilos e temas
├── vercel.json         # Configuração Vercel
├── package.json        # Metadados do projeto
└── README.md           # Documentação
```

## 🎯 Como Jogar

1. **Objetivo**: Sobreviva o máximo de anos possível
2. **Poderes**: Mantenha Religião, Militar, Economia e Povo equilibrados
3. **Decisões**: Escolha entre duas opções em cada carta
4. **Game Over**: Se algum poder chegar a 0 ou 100, o jogo acaba
5. **Conquistas**: Desbloqueie badges por marcos especiais

## 🤖 IA Generativa

O jogo usa a API do Google Gemini para:
- Gerar eventos únicos baseados no estado do reino
- Criar narrativas contextuais e envolventes
- Adaptar a dificuldade automaticamente
- Proporcionar experiência infinitamente rejogável

## 🎨 Tecnologias

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **IA**: Google Gemini Pro API
- **Gráficos**: Chart.js
- **Fontes**: Google Fonts (Inter, Playfair Display)
- **Deploy**: Vercel
- **Áudio**: Web Audio API

## 📊 Funcionalidades

- ✅ Sistema de cartas com IA
- ✅ 4 barras de poder balanceadas
- ✅ Estatísticas e gráficos
- ✅ Sistema de conquistas
- ✅ Modo escuro/claro
- ✅ Efeitos visuais e sonoros
- ✅ Tutorial interativo
- ✅ Tooltips informativos
- ✅ Responsivo (mobile-friendly)

## 🔗 Links

- **Demo**: [reino-das-decisoes.vercel.app](https://reino-das-decisoes.vercel.app)
- **Repositório**: [GitHub](https://github.com/winsparrow/reino-das-decisoes)

## 📄 Licença

MIT License - veja o arquivo LICENSE para detalhes.

---

**Desenvolvido com ❤️ por ALEKSANDRO ALVES**