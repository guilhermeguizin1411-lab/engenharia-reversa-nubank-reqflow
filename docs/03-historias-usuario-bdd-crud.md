# 03 — Histórias de Usuário (BDD) & Especificação CRUD

## Histórias Core do Produto

### HU 01 — Fluxo de Entrada Automática
> **Como** cliente que deixa o salário misturado na conta principal, **quero** configurar regras automáticas para dividir o dinheiro entre contas fixas, Caixinhas e gastos livres assim que o Pix do salário cair, **para** não gastar o valor das contas por engano.
- **Critério 1:** Permitir vincular qualquer Caixinha ao salário por valor fixo ou percentual.
- **Critério 2:** Ao detectar entrada de salário, executar a divisão automática em segundo plano e notificar: *"Seu salário chegou e já organizamos tudo! R$ X foram para suas Caixinhas."*

### HU 02 — Trava Anti-Impulso nas Caixinhas
> **Como** cliente que guarda dinheiro para metas sérias mas acaba resgatando por impulso, **quero** ativar o Modo Trava Anti-Impulso com espera de 2h/24h, **para** ter tempo de repensar gastos desnecessários.

### HU 03 — Visualização de Saldo Limpo
> **Como** cliente que olha o saldo total e gasta acima do planejado, **quero** alternar para o "Saldo Limpo" na tela inicial, **para** saber exatamente quanto está livre para uso.

---

## Módulo CRUD — Gestão de Aporte Recorrente nas Caixinhas

| ID | Operação | História de Usuário | Prioridade |
| :--- | :--- | :--- | :--- |
| HU-C1 | **Create** | Programar Novo Aporte Recorrente | Alta (MVP) |
| HU-C2 | **Read** | Consultar Histórico e Agendamentos de Aporte | Alta (MVP) |
| HU-C3 | **Update** | Editar Valor e Frequência do Aporte Recorrente | Média (MVP) |
| HU-C4 | **Delete** | Cancelar / Excluir Aporte Automático | Média (MVP) |

### Critérios de Aceite BDD (Exemplo Update & Delete)
```gherkin
Cenário: Edição do valor do aporte com sucesso
  Dado que estou nos detalhes da Caixinha "Reserva de Emergência" com aporte de R$ 200,00 todo dia 05
  Quando altero o valor para R$ 350,00, clico em "Salvar Alterações" e confirmo com PIN de 4 dígitos
  Então o sistema atualiza o agendamento e exibe "Aporte recorrente atualizado para R$ 350,00."

Cenário: Tentativa de atualizar para valor inválido
  Dado que estou editando meu aporte recorrente
  Quando informo R$ 0,00 ou valor negativo
  Então o botão de confirmação permanece desabilitado e é exibida a mensagem "O valor mínimo para aporte é de R$ 1,00."
```
