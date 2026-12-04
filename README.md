# AprovaCNH

**Estude online e passe de primeira.** App de estudos gratuito e open source para a prova teórica da CNH (Carteira Nacional de Habilitação), com teoria, simulados e acompanhamento de progresso.

> *Free, open-source study app for the Brazilian driver's license (CNH) theory exam — lessons, practice tests and progress tracking, in Portuguese.*

## Funcionalidades

**Área do aluno**
- **Teoria** — conteúdo organizado por categorias e aulas
- **Simulados** — provas de treino com correção e tela de resultado
- **Progresso** — acompanhamento do desempenho e das questões respondidas
- Cadastro, login, recuperação de senha e onboarding

**Painel administrativo**
- Gestão de categorias, aulas e questões
- Importação de questões em lote via CSV
- Dashboard com visão geral do conteúdo

## Stack

- [Angular 21](https://angular.dev) (standalone components, signals, zoneless)
- [Tailwind CSS](https://tailwindcss.com)
- [Supabase](https://supabase.com) (auth e banco de dados)
- TypeScript

## Rodando localmente

**Pré-requisito:** Node.js 20+

```bash
npm install
npm run dev
```

### Modo demo vs. Supabase

Sem configuração, o app roda em **modo demo**, com dados de exemplo salvos no `localStorage` do navegador.

Para usar um backend real, crie um arquivo `.env.local` na raiz:

```env
VITE_SUPABASE_URL=https://SEU-PROJETO.supabase.co
VITE_SUPABASE_ANON_KEY=sua-anon-key
```

## Estrutura

```
src/
├── pages/
│   ├── auth/     # login, cadastro, recuperação, onboarding
│   ├── app/      # dashboard, teoria, aulas, simulados, progresso, conta
│   └── admin/    # categorias, aulas, questões, importação CSV
├── services/     # auth, conteúdo, Supabase, banco mock
├── guards/       # proteção de rotas
└── utils/        # parser de CSV
```

## Contribuindo

Contribuições são bem-vindas — correções no banco de questões, novas funcionalidades, acessibilidade e testes.

1. Faça um fork do repositório
2. Crie uma branch (`git checkout -b minha-melhoria`)
3. Faça commit das mudanças e abra um Pull Request

Encontrou uma questão com resposta errada ou desatualizada em relação às normas do CONTRAN? Abra uma issue.

## Licença

[MIT](LICENSE)
