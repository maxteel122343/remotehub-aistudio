# RemoteHub Super App — Prompt Completo para AI Studio

Crie um aplicativo Android moderno chamado **RemoteHub** usando **Kotlin + Jetpack Compose + Material 3**.

## Objetivo
Super app de trabalho remoto e nômades digitais que transforma listas curadas do GitHub em ferramentas úteis no celular.

## Design
- Light mode limpo e profissional
- Fundo claro (#F7F9FC), superfícies brancas, acentos em azul/teal
- Cards arredondados, bastante espaço em branco, tipografia clara
- Mobile-first, bottom navigation
- Visual editorial e moderno (não genérico)

## Arquitetura — 9 Seções Principais

### 1. Home
- Saudacao personalizada + busca global
- Alertas inteligentes (“3 vagas com 80%+ match”)
- Streak de atividade
- Vagas do dia + empresas em destaque
- Preview do ranking de cidades
- Atalhos para Mapa, IA Match, Tracker de Visto

### 2. Vagas
- Agregador de vagas (cards com título, empresa, salário, tags, % match)
- Filtros: remoto, Work from Anywhere, 4-day week, salary transparency, timezone overlap
- Modo swipe estilo Tinder para explorar
- Seção Freelance separada
- Detector de scam
- Status de candidatura + timeline visual
- Favoritos

### 3. Empresas
- Diretório de empresas Remote DNA
- Remote DNA Score próprio
- Comparador lado a lado (2–3 empresas)
- Filtro “Empresas que contratam do seu país”
- Cards com logo, stack, política remota, região

### 4. Nômades
- Mapa interativo real (Google Maps ou OpenStreetMap) com bolhas coloridas por custo/wifi/segurança
- Ranking de cidades
- Calculadora salário × custo de vida
- Tracker de dias de visto (Schengen / Digital Nomad Visa)
- Housing + coworking + grants de relocation
- Combinação Vaga + Cidade + Housing

### 5. Recursos
- Categorias: Job Boards, Ferramentas, Artigos, Livros, Comunidades, Insurance, Finance, Visas, Gear, Equipamento
- Cards limpos com favoritos
- Busca interna

### 6. IA Match
- Matching avançado com explicação do porquê
- Gerador de cover letter
- Resumo automático da vaga (5 bullets)
- Recomendação de cidade com IA
- Detecção de skills faltando
- Chat com IA sobre os repositórios

### 7. Perfil
- Skills em tags + foto
- Estatísticas e gráficos
- Conquistas e desafios (“Aplica em 5 vagas”, streak, badges)
- Alertas por palavra-chave
- Histórico de candidaturas

### 8. Comunidade
- Usuário cria e compartilha setup de trabalho
- Track & share de gastos / custo de vida real
- Ranking de cidades mais populares no app
- Feed leve de contribuições

### 9. Ferramentas
- Calculadora salário × custo de vida
- Timezone matcher
- Tracker de visto (atalho)
- Exportar listas (PDF/CSV)
- Lista de grants de relocation

## Fontes de dados
Use os arquivos dentro da pasta `/sources` como base inicial de dados curados (empresas, job boards, recursos de nômades, ferramentas).

## Requisitos técnicos
- Kotlin + Jetpack Compose + Material 3
- Room para dados locais
- Arquitetura limpa e componentizada
- Código pronto para expansão futura
- Light mode profissional

Entregue o aplicativo completo, funcional e visualmente polido com as 9 seções implementadas.
