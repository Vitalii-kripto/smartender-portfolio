# Smartender — workflow and validation / Рабочий процесс

## From tender to commercial decision
1. Discover procurement notices and filter by subject, source and deadlines.
2. Open a tender in CRM; keep the associated document package and status.
3. Extract line items, quantities, units, requirements and source evidence.
4. Compare requirements against catalog products; keep unsupported matches separate.
5. Review legal obligations, deadlines, payment and delivery conditions.
6. Calculate purchase, sale, delivery costs and margin; review before submission.

## Демонстрационный сценарий (условные данные)
В документации указаны: геотекстиль 300 г/м², 2 800 м², рулон 100 м². Необходимый объём — 28 рулонов. Если предельная цена равна 80 ₽/м², то предельная сумма — 224 000 ₽. Это искусственный пример расчёта, не результат фактического запуска приложения.

| Field | Example | Validation |
|---|---|---|
| Quantity | 2 800 m² | Preserve original unit |
| Roll area | 100 m² | Do not confuse packing with ordered quantity |
| Rolls | 28 | Derived from quantity / roll area |
| Maximum unit price | 80 RUB/m² | Preserve source and tax basis |
| Maximum total | 224 000 RUB | Recalculate using decimal arithmetic |

## Engineering and quality
Validation concerns include missing characteristics, price-unit ambiguity, duplicate positions, numeric ranges, evidence provenance and persisted results after a reload. When extraction is incomplete, the interface should show uncertainty rather than assert unsupported compliance. This page describes a workflow and validation priorities, not measured accuracy or completed production acceptance.
