# InjetFlow

Power Automate flow to log production and scrap data from injection molding machines. Instead of filling spreadsheets manually, operators submit a Microsoft Forms entry and the flow handles the calculations and saves everything to Excel Online.

## Tools

- Microsoft Power Automate (Cloud)
- Microsoft Forms
- Excel Online (Business)

## How it works

1. Triggers when a new production report is submitted through Microsoft Forms.
2. Reads the form fields: machine, product, operator, operator ID, shift, produced quantity, scrap quantity, and scrap reason.
3. Calculates approved units (`QuantidadeProduzida - QuantidadeRefugada`).
4. Calculates the scrap percentage (`(QuantidadeRefugada / QuantidadeProduzida) * 100`).
5. Evaluates whether the scrap rate is above 5% (condition set up for future alert notifications).
6. Appends a new row with all fields and calculated metrics to `TabelaProducao.xlsx`.

## Data logged to Excel

- `DataHora`
- `Maquina`
- `Produto`
- `Operador` / `MatriculaOperador`
- `Turno`
- `QuantidadeProduzida`
- `QuantidadeRefugada`
- `MotivoRefugo`
- `QuantidadeAprovada` *(calculated)*
- `PercentualRefugo` *(calculated)*

## Screenshots

**Microsoft Forms input:**

![Microsoft Forms](./forms-input.png)

**Power Automate flow:**

![InjetFlow overview](./flow-overview.png)

**Excel Online output (`TabelaProducao.xlsx`):**

![Excel production table](./excel-output.png)
