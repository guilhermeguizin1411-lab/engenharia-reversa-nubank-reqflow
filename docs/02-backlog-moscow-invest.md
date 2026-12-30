# 02 — Backlog Priorizado via MoSCoW & Auditoria INVEST

## Priorização MoSCoW (10 Histórias de Usuário)

### Must Have (Essencial para o MVP)
- **HU 01 — Fluxo de Entrada Automática (Fim do Saldo Misturado):** separa automaticamente contas fixas e metas assim que o salário cai. *(Auditoria INVEST: S = Épico; recomendação técnica de fatiar em detecção de entrada de salário + subconta reservada.)*
- **HU 02 — Visualização de Saldo Limpo na Tela Inicial:** exibe `Saldo Total − Saldo Comprometido`, eliminando a ilusão de saldo. *(Auditoria INVEST: depende da HU 01; front-end pode paralelizar via mock.)*
- **HU 03 — Pagamento Automático de Boletos Importantes:** integra contas essenciais cadastradas à reserva criada na HU 01.

### Should Have (Alta Relevância)
- **HU 04 — Alertas de Limite de Gastos Semanais:** disparo push ao atingir 70% do teto definido.
- **HU 05 — Categorização Automática de Gastos:** classificação automática via MCC das transações.
- **HU 06 — Edição Manual do Valor Guardado:** ajuste flexível em tempo real liberando/reservando saldo.

### Could Have (Diferenciais Comportamentais)
- **HU 07 — Trava Anti-Impulso nas Caixinhas:** janela de espera (2h ou 24h) antes da liberação do resgate em metas longas.
- **HU 08 — Arredondamento de Centavos para Caixinha:** acumula micro-diferenças de compras e transfere em lote único diário (evitando sobrecarga no banco de dados).
- **HU 09 — Extrato com Gráfico de Futuro:** projeção de saldo de 15 dias com base em contas agendadas.

### Won't Have (Fora do escopo inicial)
- **HU 10 — Assistente Financeiro Completo por IA Conversacional:** postergado para fase seguinte após consolidação da base de dados e Open Finance.
