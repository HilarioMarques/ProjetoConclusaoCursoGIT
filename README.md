# Sistema de Biblioteca (POO em Python)

Sistema simples de gerenciamento de biblioteca, feito **apenas com Programação Orientada a Objetos**. Não usa bibliotecas externas, só a biblioteca padrão do Python (3.10 ou superior).

## O que o sistema faz

- Cadastra itens no acervo (livros, revistas e DVDs).
- Cadastra usuários (alunos e professores).
- Realiza empréstimos e devoluções.
- Calcula multa por atraso, com valor e prazo diferentes para cada tipo de item.
- Impede operações inválidas: item já emprestado, item ou usuário inexistente, limite de empréstimos excedido e cadastro duplicado.

## Como executar

```bash
python sistema_biblioteca.py
```

O programa abre um **menu interativo no terminal**. O usuário digita o número da operação e responde às perguntas na tela:

| Opção | Operação |
|---|---|
| 1 | Listar acervo |
| 2 | Cadastrar item (livro, revista ou DVD) |
| 3 | Cadastrar usuário (aluno ou professor) |
| 4 | Listar usuários e quantos empréstimos cada um tem |
| 5 | Emprestar item |
| 6 | Devolver item (aceita uma data de devolução para simular atraso e multa) |
| 7 | Listar empréstimos ativos |
| 8 | Executar uma demonstração automática |
| 0 | Sair |

O sistema já inicia com 4 itens (`L001`, `L002`, `R001`, `D001`) e 2 usuários (`2024001` e `P001`) para facilitar o teste. Códigos e matrículas não diferenciam maiúsculas de minúsculas.

Dica: para testar a multa, empreste um item e, na devolução, informe uma data posterior ao prazo, por exemplo `2026-12-30`.

## Estrutura das classes

| Classe | Papel |
|---|---|
| `Item` (abstrata) | Base de todos os itens do acervo |
| `Livro`, `Revista`, `DVD` | Tipos de item, cada um com prazo e multa próprios |
| `Usuario` | Base dos usuários, controla os empréstimos ativos |
| `Aluno`, `Professor` | Usuários com limites diferentes (3 e 5 empréstimos) |
| `Emprestimo` | Liga um item a um usuário e calcula a multa |
| `Biblioteca` | Coordena acervo, usuários e empréstimos |
| `Menu` | Interface interativa de terminal |
| `Aplicacao` | Executa a demonstração automática (opção 8 do menu) |
| `BibliotecaError` e derivadas | Exceções do domínio |

## Regras de empréstimo

| Item | Prazo | Multa por dia |
|---|---|---|
| Livro | 14 dias | R$ 1,50 |
| Revista | 7 dias | R$ 1,00 |
| DVD | 3 dias | R$ 3,00 |

| Usuário | Limite de empréstimos |
|---|---|
| Aluno | 3 |
| Professor | 5 |

## Contribuidores

Projeto final do curso de Git e GitHub. Cada pessoa abaixo fez uma alteração por Pull Request.

| Nome | Contribuição |
|---|---|
| Suelen | Seção "Contribuidores" no README |
| Cauã | Nova classe `Jornal` no acervo |
| Matheus | Novo tipo de usuário `Visitante` |
| Jeferson | Dias restantes na listagem de empréstimos |
| Cleberson | Busca de itens por título no menu |