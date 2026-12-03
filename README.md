# 🦋 Jardim da Íris — Planner Pessoal (Snoopy & Totoro)

Aplicativo web completo em **um único arquivo `index.html`** para organizar sua vida inteira — funcionando tanto **offline no computador** quanto **online no GitHub Pages** (PC e celular), personalizado com **borboletinhas animadas**, **Snoopy** e **Totoro**!

## ✨ O que tem no aplicativo

- **🦋 Início (Visão Geral):** painel com Snoopy e Totoro mostrando o resumo do dia (saldo do mês, calorias, pontos saudáveis, tarefas de hoje, próxima prova, hard skills, livros e desejos).
- **💰 Finanças:** controle de entradas (quanto dinheiro entrou) e gastos do mês, saldo disponível, taxa de economia, teto mensal e gráfico de distribuição por categoria.
- **💼 Vagas:** acompanhe as candidaturas e em qual etapa do processo seletivo você está (Kanban visual por etapas + lista detalhada + botão de avançar etapa em 1 clique).
- **🗓️ Planner Semanal:** checklists de tarefas por dia da semana (Seg a Dom), metas da semana, backlog sem dia fixo, recorrência semanal e botão para trazer pendentes da semana passada.
- **💻 Hard Skills:** trilhas editáveis já iniciadas com **SQL, Python, Excel e Power BI** (+ adicionar novas skills), checklist de tópicos, nível atual e registro de horas estudadas.
- **🌿 Vida Saudável + Gamificação:** quadro semanal de hábitos (exercícios físicos, alimentação equilibrada, 2L de água, sono, frutas/vegetais, alongamento), **pontos semanais com níveis do Totoro & Snoopy**, copos de água clicáveis, diário de treinos e recompensa pessoal da semana.
- **🥗 Dieta & Contagem Automática de Calorias:**
  - Espaço para salvar seu **Plano de Dieta** (com soma automática de calorias por refeição e botão *"Segui a dieta"* em 1 clique).
  - Diário alimentar do dia com **cálculo automático de calorias, proteínas, carboidratos e gorduras** a partir de texto livre (ex.: `"2 ovos mexidos, 1 pão francês e 1 café com leite"` ou `"150g frango grelhado + 100g arroz"`).
  - **Modo Híbrido (Offline + Online no GitHub Pages):** já conta calorias offline com uma base de **200+ alimentos brasileiros (Tabela TACO/IBGE)** e, quando está online no GitHub Pages, consulta automaticamente a API pública brasileira do **Open Food Facts** para produtos e marcas industrializadas, salvando tudo em cache local!
- **🛍️ Quero Comprar (Lista de Desejos):** organize itens por prioridade, acompanhe quanto já guardou, compare com o saldo do mês e lance automaticamente em Finanças quando clicar em **"Comprei!"**.
- **📚 Livros:** meta anual de leitura, livros **lendo agora** (com progresso de páginas), **livros lidos** (com estrelas e espaço amplo para comentários/resenhas/citações) e **fila de livros que quero ler**.
- **🎓 Cronograma de Provas da Faculdade:** contagem regressiva automática, visualização em lista e calendário mensal, checklist de revisão por prova, registro de notas com média e exportação `.ics` para o Google Agenda.
- **⚙️ Ajustes & Backup:** tema Claro (*Jardim*) / Escuro (*Floresta Noturna*), ligar/desligar borboletinhas, metas personalizadas e **Exportar/Importar Backup em `.json`**.

## 🚀 Como publicar online no GitHub Pages

1. Crie uma conta (ou entre) no [GitHub](https://github.com).
2. Clique em **New repository**, dê um nome (por exemplo: `meu-planner-vida`), deixe como **Public** e clique em **Create repository**.
3. Clique em **uploading an existing file** (ou **Add file → Upload files**) e arraste os arquivos `index.html` e `README.md` desta pasta.
4. Clique em **Commit changes**.
5. Vá em **Settings → Pages** (menu lateral esquerdo).
6. Em **Build and deployment → Branch**, escolha **`main`** e pasta **`/ (root)`**, e clique em **Save**.
7. Em ~1 minuto, seu app estará online em:  
   `https://SEU-USUARIO.github.io/meu-planner-vida/`

> 💡 **Dica:** Online no GitHub Pages, o app abre em qualquer celular (você pode clicar em *"Adicionar à tela inicial"* no Chrome/Safari para usar como um app nativo!) e a **contagem automática de calorias** ganha ainda a busca online de marcas/produtos via Open Food Facts!
