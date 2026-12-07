```diff
- Esse projeto está em desenvolvimento e o código inicial ainda não foi disponibilizado.
```

# Análise de Coocorrência de Diagnósticos em Prontuários

Script em Python para identificar e ranquear os pares de diagnósticos (comorbidades) mais frequentes em registros clínicos de pacientes.

## Sobre o Projeto

Na análise de dados de saúde, entender quais condições clínicas costumam aparecer juntas ajuda na triagem, prevenção e planejamento de cuidados. Este projeto utiliza apenas a biblioteca padrão do Python para processar uma lista de prontuários, remover diagnósticos duplicados por paciente e calcular a frequência de cada combinação de pares.

### Principais Funcionalidades

- **Deduplicação por paciente:** Garante que um diagnóstico registrado mais de uma vez no mesmo prontuário não distorça a contagem.
- **Padronização de pares:** Ordena os diagnósticos antes de gerar as combinações para evitar contagens separadas de pares equivalentes (ex.: `A + B` e `B + A`).
- **Ranking de prevalência:** Exibe os pares mais comuns acompanhados da proporção em relação ao total de pacientes analisados.

## Tecnologias Utilizadas

- **Python 3** (sem dependências externas)
- `itertools.combinations` — geração eficiente de pares únicos por prontuário.
- `collections.Counter` — contagem e ordenação das ocorrências.

## Como Executar

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/seu-repositorio.git
   cd seu-repositorio
   ```

2. Execute o script principal:
   ```bash
   python main.py
   ```
   *(Substitua `main.py` pelo nome do arquivo do seu script, caso seja diferente).*

## Exemplo de Entrada e Saída

### Entrada (`prontuarios`)
```python
prontuarios = [
    {"id": 1, "diagnosticos": ["hipertensão", "diabetes tipo 2"]},
    {"id": 2, "diagnosticos": ["insuficiência renal", "hipertensão"]},
    {"id": 3, "diagnosticos": ["hipertensão", "diabetes tipo 2", "obesidade", "hipertensão"]},
]
```

### Saída no Terminal
```text
diabetes tipo 2 + hipertensão: 2 de 3 pacientes
hipertensão + insuficiência renal: 1 de 3 pacientes
diabetes tipo 2 + obesidade: 1 de 3 pacientes
hipertensão + obesidade: 1 de 3 pacientes
```

## Possíveis Melhorias Futuras

- Leitura de dados a partir de arquivos externos (`.csv`, `.json` ou bancos de dados).
- Suporte para análise de trios ou $n$-uplas de comorbidades.
- Cálculo de métricas adicionais de associação (como suporte, confiança e *lift*).
- Exportação dos resultados em relatórios ou gráficos.

## Licença

Este projeto está sob a licença MIT. Sinta-se à vontade para usar e adaptar conforme necessário.
