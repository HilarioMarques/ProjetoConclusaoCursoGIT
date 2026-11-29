# Sistema de Biblioteca (POO em Python)

Sistema simples de gerenciamento de biblioteca, feito **apenas com Programação Orientada a Objetos**. Não usa bibliotecas externas, só a biblioteca padrão do Python (3.10 ou superior).

## O que o sistema faz

- Cadastra itens no acervo (livros, revistas e DVDs).
- Cadastra usuários (alunos e professores).
- Realiza empréstimos e devoluções.
- Calcula multa por atraso, com valor e prazo diferentes para cada tipo de item.
- Impede empréstimos inválidos: item já emprestado, item ou usuário inexistente e limite de empréstimos excedido.

## Como executar

```bash
python sistema_biblioteca.py
```

O programa roda uma demonstração que mostra empréstimos válidos, erros de negócio e o cálculo de multa.

## Estrutura das classes

| Classe | Papel |
|---|---|
| `Item` (abstrata) | Base de todos os itens do acervo |
| `Livro`, `Revista`, `DVD` | Tipos de item, cada um com prazo e multa próprios |
| `Usuario` | Base dos usuários, controla os empréstimos ativos |
| `Aluno`, `Professor` | Usuários com limites diferentes (3 e 5 empréstimos) |
| `Emprestimo` | Liga um item a um usuário e calcula a multa |
| `Biblioteca` | Coordena acervo, usuários e empréstimos |
| `Aplicacao` | Executa a demonstração |
| `BibliotecaError` e derivadas | Exceções do domínio |

## Conceitos de POO aplicados

- **Abstração:** `Item` define o que todo item deve ter (`prazo_dias`, `multa_diaria`, `descricao`) sem implementar os detalhes.
- **Encapsulamento:** atributos privados (`_disponivel`, `_emprestimos_ativos`) acessados por propriedades e métodos.
- **Herança:** `Livro`, `Revista` e `DVD` herdam de `Item`; `Aluno` e `Professor` herdam de `Usuario`.
- **Polimorfismo:** `Biblioteca` e `Emprestimo` tratam qualquer `Item` do mesmo jeito, mas cada tipo responde com seu próprio prazo e multa.
- **Tratamento de exceções:** erros de regra de negócio têm classes próprias.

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
