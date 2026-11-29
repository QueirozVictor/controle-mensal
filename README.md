# Controle mensal

Aplicação web para acompanhar receitas, despesas e metas de economia por mês. O projeto usa Next.js e mantém os dados no navegador, com regras financeiras e persistência organizadas em módulos independentes da interface.

**Demonstração:** [controle-mensal-alpha.vercel.app](https://controle-mensal-alpha.vercel.app/)

## Funcionalidades

- Cadastro e organização de receitas e despesas por tipo, categoria, descrição, valor e data.
- Resumo mensal de receitas, despesas, saldo e despesas agrupadas por categoria.
- Gerenciamento de categorias de receita e despesa. Os lançamentos referenciam categorias por identificador; a exclusão de uma categoria associada a lançamentos é bloqueada, e cada tipo mantém ao menos uma categoria.
- Definição de meta de economia por mês e comparação da meta com o saldo calculado.
- Persistência local no navegador e migração de dados do formato anterior.
- Validação e normalização centralizadas, inclusive para dados carregados do armazenamento.

## Tecnologias

- [Next.js](https://nextjs.org/) 16
- [React](https://react.dev/) 19
- [TypeScript](https://www.typescriptlang.org/)
- CSS
- [Jest](https://jestjs.io/) e [Testing Library](https://testing-library.com/) para testes
- ESLint para análise estática

## Executar localmente

### Pré-requisitos

- Node.js e npm instalados.

A versão mínima de Node.js não está declarada nos arquivos do projeto.

### Instalação e desenvolvimento

```bash
git clone https://github.com/QueirozVictor/controle-mensal.git
cd controle-mensal
npm install
npm run dev
```

Abra [http://localhost:3000](http://localhost:3000) no navegador.

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o servidor de desenvolvimento Next.js. |
| `npm run build` | Gera a versão de produção. |
| `npm run start` | Inicia o servidor para a versão de produção já compilada. |
| `npm run lint` | Executa o ESLint. |
| `npm test` | Executa os testes com Jest. |
| `npm run test:watch` | Executa os testes em modo de observação. |

Para executar em produção, rode `npm run build` e depois `npm run start`.

## Estrutura do projeto

```text
src/
├── app/            # Rotas e layout Next.js, incluindo lançamentos e resumo
├── components/     # Componentes da interface
├── context/        # Coordenação do estado e das operações da aplicação
├── domain/         # Regras de negócio e cálculos financeiros
├── hooks/          # Hooks React
├── repositories/   # Contratos de persistência e adaptadores LocalStorage
├── styles/         # Estilos
├── test/           # Testes
├── types/          # Tipos e contratos do domínio
└── utils/          # Validação e normalização dos registros
```

O cálculo mensal central está em `src/domain/resumoFinanceiro.ts`; a validação dos registros fica em `src/utils/validarRegistro.ts`. A camada `src/repositories` contém contratos assíncronos e adaptadores locais para registros, categorias e metas. `src/context/Context.tsx` coordena as operações, persistindo as alterações antes de atualizar o estado publicado.

## Dados e armazenamento

Os dados são guardados no `localStorage` do navegador, nas chaves `controle-financeiro.registros`, `controle-financeiro.categorias` e `controle-financeiro.metas`. Não é necessário configurar banco de dados ou arquivo de ambiente para executar a aplicação conforme o código disponível.

Na primeira leitura, o aplicativo tenta migrar dados da chave antiga `registros`, preservando essa chave. A migração completa os campos de categoria e data que faltavam nos registros antigos. Dados corrompidos, registros inválidos, IDs duplicados ou versões desconhecidas interrompem a leitura sem substituir os dados existentes.

As datas são tratadas como datas civis no formato `YYYY-MM-DD`. Valores aceitam até duas casas decimais, e os totais são calculados em centavos. Metas são associadas a uma competência mensal no formato `YYYY-MM`; definir o valor como zero remove a meta daquele mês.

## Limites de segurança

O armazenamento local é vinculado ao perfil do navegador. Não há autenticação nem sincronização entre usuários ou dispositivos. Quem tem acesso ao perfil do navegador pode ler, alterar ou apagar esses dados; portanto, não armazene segredos ou credenciais no aplicativo. A validação no cliente ajuda a evitar inconsistências acidentais, mas não protege contra adulteração deliberada.




Desenvolvido por [Victor Queiroz](https://github.com/QueirozVictor).
