# OffshoreOps 14x14 — Gestão de Escalas e Logística de Embarque

Aplicação web desenvolvida para controle operacional de POB (*People on Board*), acompanhamento automático de ciclos de embarque **14x14** e monitoramento de conformidade de certificações obrigatórias do setor offshore (**CBSP** e **HUET**).

## Funcionalidades
- **Painel de Indicadores (KPIs):** Contagem em tempo real de profissionais embarcados (POB), alertas de desembarque nos próximos 3 dias e controle de certificações próximas ao vencimento.
- **Gestão de Ciclo 14x14:** Cálculo automático da data prevista de desembarque e barra de progresso do turno a bordo.
- **Filtros Operacionais:** Filtragem por unidade marítima (FPSO) e busca rápida por profissional ou especialidade técnica.
- **Persistência Local:** Armazenamento de escalas e movimentações via `localStorage`.

## Tecnologias Utilizadas
- HTML5, CSS3 (Tailwind CSS)
- JavaScript (ES6+)
