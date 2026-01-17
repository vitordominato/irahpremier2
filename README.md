# IRAH–Premier (Índice de Risco Assistencial Hospitalar — Premier)

Aplicativo Streamlit para cálculo do escore composto IRAH–Premier em instituições de transição de cuidados.

- Entrada: escores originais das escalas (Charlson, Fugulin, MRC, ASG, FOIS, Polifarmácia)
- Saída: normalização (0–100), aplicação de pesos, escore final e classificação (Baixo/Moderado/Alto)
- Este app não armazena dados sensíveis de forma persistente (apenas sessão)

## Como executar

1. Crie e ative um ambiente virtual (opcional, recomendado)
2. Instale dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Rode o app:
   ```bash
   streamlit run app.py
   ```

## Metodologia atual

- Pesos do índice composto:
  - Charlson 20%
  - Fugulin 20%
  - MRC 15%
  - ASG 15%
  - FOIS 15%
  - Polifarmácia 15%

- Classificação por faixas (sem gatilhos de alto risco):
  - 0–33: Baixo
  - 34–66: Moderado
  - 67–100: Alto

- Normalização (0–100) por domínio:
  - Charlson (maior = pior): linear com cap em 13 (como no app). Fórmula: `norm = min(total, 13) / 13 * 100`. Ajuste por idade opcional soma pontos ao total antes da normalização.
  - Fugulin (12–36, maior = pior): categórica por estratos assistenciais (0, 25, 50, 75, 100).
  - MRC (0–60, menor = pior): linear reverso. Fórmula: `norm = (60 - mrc) / 60 * 100`.
  - ASG (A/B/C): `A=0`, `B=50`, `C=100`.
  - FOIS (1–7, menor = pior): degraus reforçando risco nos níveis baixos: `1→100, 2→90, 3→80, 4→60, 5→40, 6→20, 7→0`.
  - Polifarmácia (nº de medicamentos, maior = pior): faixas 0/25/50/75/100 com `≥13` mapeando para 100.

> Observação: esta configuração prioriza estabilidade clínica (degraus por categoria) mantendo interpretabilidade. Caso deseje maior granularidade, podemos migrar determinadas normalizações para modelo linear (ex.: Fugulin linear 12–36; Charlson com cap 20; FOIS linear `(7 - FOIS)/6 * 100`).

## Decisões recentes

- Gatilhos de alto risco removidos (FOIS ≤ 3, Polifarmácia ≥ 13, MRC ≤ 35). A classificação agora depende exclusivamente do escore final composto.

## Aviso importante

O IRAH–Premier é uma ferramenta de apoio à decisão clínica e **não** substitui o julgamento clínico profissional nem protocolos institucionais.
