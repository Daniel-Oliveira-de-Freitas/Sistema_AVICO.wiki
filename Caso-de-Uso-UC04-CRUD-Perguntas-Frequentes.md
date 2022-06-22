**Nome**| CRUD Perguntas Frequentes
:---:|:---:|
**Descrição** | O sistema permitira que sejam cadastrados perguntas e suas respostas na página de perguntas frequentes |
**Atores** | Voluntário/Administrador |
**Prioridade** | Essencial |
**Requisitos não-funcionais associados:** | RNF01, RNF02, RNF03 |
**Pré-condições:** | Estar logado como voluntário ou administrador |
**Pós-condições:** | Poder adicionar, atualizar, ler e excluir perguntas e respostas |
**Fluxo de eventos:**
**Fluxo principal:**| 1. O ator clica em adicionar pergunta frequente 2. Sistema abre um campo para preenchimento do Título e descrição da pergunta 3. Os atores preenchem os campos 4. Clicam em enviar 5. Sistema posta pergunta |
**Fluxo de alternativo 01:**| 1. O ator clica em editar pergunta frequente 2. Sistema abre um campo para edição do Título e descrição da pergunta 3. Os atores preenchem os campos 4. Clicam em atualizar 5. Sistema atualiza pergunta|
**Fluxo de alternativo 02:**|1. O ator clica em excluir pergunta frequente 2. Sistema abre um campo para confirmar exclusão, avisando que irá excluir as respectivas respostas também 3. O ator confirma a exclusão 4. Sistema notifica que a pergunta frequente foi excluída|
**Fluxo de exceção 01:**|1. O ator clica em adicionar pergunta frequente 2. Sistema abre um campo para preenchimento do Título e descrição da pergunta 3. Os atores não preenchem os campos 4. Clicam em enviar 5. Sistema informa que os campos são obrigatórios |
**Fluxo de exceção 02:**|1. O ator clica em editar pergunta frequente 2. Sistema abre um campo para edição do Título e descrição da pergunta 3. Os atores deixam os campos vazios 4. Clicam em enviar 5. Sistema informa que os campos são obrigatórios |



* #### [Home](https://github.com/Daniel-Oliveira-de-Freitas/Sistema_AVICO/wiki)
* #### [Requisitos funcionais](https://github.com/Daniel-Oliveira-de-Freitas/Sistema_AVICO/wiki/Requisitos-Funcionais)
* #### [Requisitos não-funcionais](https://github.com/Daniel-Oliveira-de-Freitas/Sistema_AVICO/wiki/Requisitos-não-funcionais)
* #### [Regras de Negócio](https://github.com/Daniel-Oliveira-de-Freitas/Sistema_AVICO/wiki/Regras-de-Negócio)